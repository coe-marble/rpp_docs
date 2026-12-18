# Costmap buffer benchmark

Measure the extra work of moving a received Nav2 costmap into an RPP C++ snapshot.
The benchmark uses synthetic `nav2_msgs::msg::Costmap` messages with the dimensions
of the Jetski local costmap. Its default grid is 640 × 640 cells at 0.5 m per
cell, with 409,600 bytes per grid. It processes 2,000 updates per path by default.

| Path | Work for each update |
| --- | --- |
| `memcpy` | Allocate the Cap’n Proto cell field and copy in the ROS cell bytes. |
| `borrow` | Attach the ROS buffer using the generated factory for `$Anot.allowBorrowedData`. The ROS message owns the bytes. |

Both paths fill the same metadata, retain one `planar().cells()` view, and
read 64 positions across the grid. The timer includes adaptation, those reads,
and release of the temporary RPP snapshot. Input creation runs before timing.
The benchmark verifies byte equality and buffer identity, alternates which
path goes first, and checks that both paths produce the same checksum.
The scope starts after ROS delivery and ends at the native C++ consumer.
DDS, executor scheduling, Nav2’s grid publication copy, and RPC serialization
are outside the measurement. See the [C++ runtime guide](../cpp-runtime.md#borrowed-byte-buffers-in-c)
for how to use the same schema and C++ API in a plugin.

## Run the grid comparison

From `src/rpp_dev/src/rpp_demos/benchmarks/costmap_buffers`, run
`./run_all.sh` for automatic setup and ten randomized blocks.
Use `--quick-only` for a 20-update check per grid. Each block runs 64 × 64 with 5,000 updates,
640 × 640 with 2,000 updates and 1024 × 1024 with 2,000 updates per path.
`./setup.sh` runs setup separately. It first looks for suitable generated
headers in `RPP_INTERFACES_CPP_DIR` or the configured registry. If these
are missing or lack borrowing support, setup generates a private copy
from the installed `rpp_interfaces` package in the benchmark cache.

Open `grids/report.md` in the [numbered results directory](README.md#results-cooldowns-and-restarts).
The table gives the median of run means for each path and the median of
paired ratios. Each grid and repetition retains its original `worker.log`,
checksum, timings and command. `failures.json` lists unsuccessful runs.

## Manual build and run

Use a current RPP overlay and registered interfaces generated with borrowed-data
support. If your registered `CostmapSnapshot.hpp` lacks
`construct_with_borrowed()`, follow the
[registry upgrade instructions](../registry.md#upgrade-an-existing-registry).
The benchmark uses the interfaces in `RPP_HOME`, or `~/.rpp` by default.

From the ROS workspace root:

```bash
source /opt/ros/lyrical/setup.bash
source install/setup.bash
colcon --log-base log/costmap_buffers build \
  --base-paths src/rpp_dev/src/rpp_demos/benchmarks/costmap_buffers \
  --build-base build/costmap_buffers \
  --install-base install/costmap_buffers \
  --packages-select rpp_costmap_buffer_benchmark \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/costmap_buffers/local_setup.bash
ros2 run rpp_costmap_buffer_benchmark costmap_buffers
```

Pass width, height, and update count to compare other sizes:

```bash
ros2 run rpp_costmap_buffer_benchmark costmap_buffers 64 64 5000
ros2 run rpp_costmap_buffer_benchmark costmap_buffers 1024 1024 2000
```

The output reports mean, median, and 95th-percentile microseconds per update
for each path. A copy-to-borrow mean ratio above 1 means borrowing was faster
for that run. Compare different sizes to see where the copy cost outweighs
borrowed-buffer bookkeeping on your machine.
