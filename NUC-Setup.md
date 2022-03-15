To install on the lab NUCs, run:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/rahularya50/gdp-routing-capsule/master/nucinstall.sh | sudo bash
```

Then type `startgdp`, then `rungdp` (in Bash). Inside the container, run
```bash
cd gdp && rustup default nightly && cargo build
```

Finally, run
```bash
cargo run -- --env nuc --ip $(ip addr show dev eno1 | awk '/^ +inet / {split($2,a,"/"); print a[1]}') --mode switch --name <NAME>
```
to start a switch. On `gdpmobile1`, run
```bash
cargo run -- --env nuc --ip $(ip addr show dev eno1 | awk '/^ +inet / {split($2,a,"/"); print a[1]}') --mode router --name 4
```
to start the RIB. The RIB node must be started before any of the switches. Verify that the RIB detects each of the switches as they are started.

To send packets, run
```bash
cargo run -- --env nuc --ip $(ip addr show dev eno1 | awk '/^ +inet / {split($2,a,"/"); print a[1]}') --mode client --name 1 --switch-ip <SWITCH-IP>
```
The client will register with the specified switch and try to send packets to the node with (hardcoded) destination index `3`.