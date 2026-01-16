# EventProcessor Playground

The **Playground** is a command-line tool designed to test your filters and rules in an isolated environment without affecting production. It allows you to simulate log ingestion and observe how logs are transformed and what alerts are triggered.

## 🚀 Initialization

To start using the playground, you must configure the environment variables:
- **`WORK_DIR`**: The path to your playground directory (defaults to `/workdir` in the SDK).
- **`MODE`**: The operation mode, which can be `manager` or `worker` (required).

```bash
# Example: Setting environment variables and initializing
export WORK_DIR=$(pwd)/playground
export MODE=manager
./playground -init
```

This will create the following folders:
- `input/`: Where you place your log files for testing (`log.json`).
- `output/`: Where the `sew` (Simple Event Writer) and `saw` (Simple Alert Writer) plugins will save the results.
- `pipeline/filters/`: Your filter YAML files.
- `rules/`: Your rule YAML files.
- `plugins/`: Where you can place additional gRPC plugin binaries. During initialization, this folder automatically copies all existing plugins from the system directory (`/workdir/plugins/`).
- `pipeline/config.yaml`: Basic engine configuration (active tenants and plugins).

## 🛠️ How to Use It

### 1. Prepare the Input Logs
Place one or more JSON log files in the `input/` directory. The playground will automatically scan this folder and ingest every file it finds. Ensure that the `dataType` and `tenantId` fields in your logs match your filters and rules.

Example `input/log.json`:
```json
{
  "dataType": "syslog",
  "tenantId": "ce66672c-e36d-4761-a8c8-90058fee1a24",
  "raw": "<34>Jan 16 20:01:17 my-hostname sshd[1234]: Failed password for invalid user admin from 192.168.1.100 port 54321 ssh2"
}
```

### 2. Define Filters and Rules
Place your YAML files in their respective folders. For example:
- `pipeline/filters/syslog.yaml`
- `rules/brute_force.yaml`

### 3. Run the Test
Once your logs and configurations are ready, simply run the playground. It will automatically detect your `WORK_DIR` and process all logs in the `input/` folder:

```bash
# Process all logs in the input directory
./playground
```

## 🔍 Inspecting Results

The playground will process the log through all stages (Parsing -> Analysis -> Correlation) and save the results in the `output/` folder:

- **Parsed Events**: Saved in `output/resulting_log.json` (via the `sew` plugin).
- **Generated Alerts**: Saved in `output/resulting_alert.json` (via the `saw` plugin).

If you don't see any files in `output/`, check the console logs to identify errors in your filter logic or CEL rules.

## 💡 Tips
- **Pre-loading**: Unlike production, the playground loads YAML files at startup. If you make changes to your YAML files, you must restart the playground.
- **Environment Variables**: 
  - `WORK_DIR`: Must point to the folder containing your configuration and logs. Default: `/workdir`.
  - `MODE`: Set to `manager` for the main engine or `worker` for distributed processing. Required by the SDK.
