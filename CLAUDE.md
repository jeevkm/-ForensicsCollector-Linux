# CLAUDE.md - ForensicsCollector-Linux

## Project Overview

Linux forensic evidence collection toolkit — a set of Python 3 scripts that gather system, network, process, user, and storage information from Linux (SUSE) systems for forensic analysis. A master orchestrator script runs all collectors sequentially.

**Author:** Jeevan Shetty
**Language:** Python 3
**Target OS:** SUSE Linux (most scripts work on any Linux distribution)

## Repository Structure

The project has a flat structure with no subdirectories. All scripts live at the repository root.

```
master_evidence_Collector_final.py   # Main orchestrator — runs all scripts below
collect_*.py                         # 8 data collection modules
discover_*.py                        # 5 discovery/enumeration modules
get_*.py                             # 2 information-gathering modules
```

### Module Categories

| Prefix       | Purpose                          | Scripts |
|-------------|----------------------------------|---------|
| `collect_`  | Gather raw forensic data          | `collect_ram_content.py`, `collect_network_info.py`, `collect_dns_cache.py`, `collect_running_processes.py`, `collect_network_connections.py`, `collect_network_programs.py`, `collect_open_files.py` |
| `discover_` | Enumerate system state            | `discover_open_ports.py`, `discover_network_shares.py`, `discover_active_network_shares.py`, `discover_connected_users.py`, `discover_storage_devices.py` |
| `get_`      | Retrieve system/environment info  | `get_system_details.py`, `get_environment_variables.py` |

## How to Run

### Run all collectors at once

```bash
python3 master_evidence_Collector_final.py
```

This invokes every module via `subprocess.check_output` and reports success/failure counts.

### Run an individual collector

```bash
python3 collect_network_info.py
python3 discover_open_ports.py
```

Each script is self-contained and can be executed independently.

### Output location

All scripts write forensic output to subdirectories under `/tmp/forensics/`:

| Script                            | Output directory                          |
|----------------------------------|-------------------------------------------|
| `collect_ram_content.py`         | `/tmp/forensics/ram/`                     |
| `collect_network_info.py`        | `/tmp/forensics/network/`                 |
| `collect_dns_cache.py`           | `/tmp/forensics/dns/`                     |
| `collect_running_processes.py`   | `/tmp/forensics/processes/`               |
| `collect_network_connections.py` | `/tmp/forensics/network_connections/`     |
| `collect_network_programs.py`    | `/tmp/forensics/network_programs/`        |
| `collect_open_files.py`          | `/tmp/forensics/open_files/`              |
| `discover_open_ports.py`         | `/tmp/forensics/open_ports/`              |
| `discover_network_shares.py`     | `/tmp/forensics/network_shares/`          |
| `discover_active_network_shares.py` | `/tmp/forensics/active_network_shares/` |
| `discover_connected_users.py`    | `/tmp/forensics/connected_users/`         |
| `discover_storage_devices.py`    | `/tmp/forensics/storage_devices/`         |
| `get_system_details.py`          | `/tmp/forensics/system_details/`          |
| `get_environment_variables.py`   | `/tmp/forensics/environment_variables/`   |

## Dependencies

### Python packages

- **psutil** — used only in `get_system_details.py` for boot time calculation

There is no `requirements.txt`. Install manually:

```bash
pip3 install psutil
```

### System commands required

Scripts invoke these Linux commands via `subprocess`:

`dd`, `ip`, `ss`, `getent`, `ps`, `lsof`, `w`, `mount`, `lsblk`

Some commands (e.g., `dd` on `/proc/kcore`, `lsof`) require **root privileges**.

## Build System

None. This is a pure Python project with no build step, no `setup.py`, no `pyproject.toml`, and no package configuration.

## Testing

No test suite exists. There are no test files, no testing framework configuration, and no CI/CD pipeline.

## Code Conventions

### Architecture pattern

Most modules follow this pattern:

1. A **class** encapsulating the collection logic (e.g., `NetworkInfoCollector`, `OpenPortsDiscoverer`)
2. `__init__(self, output_dir)` — accepts the output directory
3. One or more **collection methods** that run system commands via `subprocess.check_output()` and return decoded strings
4. `save_output_to_file(self, output, filename)` — writes output to a file in `output_dir`
5. An `if __name__ == "__main__":` block that sets up `/tmp/forensics/<category>/`, instantiates the class, runs collection, and prints the output path

Exception: `get_system_details.py` and `get_environment_variables.py` use standalone functions instead of classes.

### Error handling

- `subprocess.CalledProcessError` is caught and returned as a string (not re-raised)
- Some scripts catch broader `Exception` types
- Errors are printed to stdout; no logging framework is used

### Naming conventions

- **Files:** `snake_case` with prefix indicating category (`collect_`, `discover_`, `get_`)
- **Classes:** `PascalCase` (e.g., `NetworkInfoCollector`, `OpenPortsDiscoverer`)
- **Methods/functions:** `snake_case` (e.g., `collect_routing_table`, `save_output_to_file`)
- **Docstrings:** Each file has a module-level docstring with Description, Author, Chapter, and Usage fields

### Output paths

All output paths are **hardcoded** to `/tmp/forensics/<category>/`. There is no configuration file or CLI flag to change this.

## Known Issues

- `master_evidence_Collector_final.py` references `monitor_syslog_activity.py` in its script list, but **this file does not exist** in the repository. Running the master script will report a failure for this module.
- No privilege checks — scripts that need root access (e.g., `collect_ram_content.py` using `dd` on `/proc/kcore`) will fail silently without elevated permissions.
- No `requirements.txt` or dependency management.

## Guidelines for AI Assistants

- **Flat structure:** All scripts are at the repo root. Do not create subdirectories for source code unless the project is being restructured.
- **Preserve the module pattern:** New collector scripts should follow the existing class-based pattern with `__init__`, collection methods, and `save_output_to_file`.
- **Register new scripts** in `master_evidence_Collector_final.py`'s `scripts_to_execute` list.
- **Output directory convention:** Use `/tmp/forensics/<descriptive_name>/` for any new output.
- **Keep scripts self-contained:** Each script must be independently runnable via `python3 <script>.py`.
- **No build step:** Do not introduce build tooling unless explicitly requested.
- **Root privilege awareness:** Document if a new script requires elevated privileges.
- **psutil is the only external dependency.** Avoid adding new external dependencies without justification.
