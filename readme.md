# Super Deduper

A MarkLogic document deduplication tool that automatically identifies and merges duplicate documents.

## What It Does

Super Deduper processes your MarkLogic database to find documents with identical content and consolidate them:

1. **Identify** - Calculates content hashes to find duplicates
2. **Gather** - Groups duplicates and plans the merge
3. **Relink** - Consolidates duplicates (keeps oldest, removes others)
4. **Cleanup** - Removes temporary processing tags

## Quick Start

### Prerequisites

- Java 8+ on the client machine
- CoRB JAR files in a `vendor/` folder:
  - `marklogic-xcc-10.0.7.jar`
  - `marklogic-corb-2.5.2.jar`

### Configuration

Edit `config/variables.sh`:

```bash
export SD_HOST=localhost      # MarkLogic host
export SD_PORT=9000           # XCC port
export SD_USER=admin          # Username
export SD_PASS=admin          # Password
export SD_ENTITY_LIST=MyEnt   # Entity types to process
```

Create `config/variable_overrides.sh` for environment-specific settings (optional).

### Run

```bash
# Build the distribution
npm run build

# Deploy to MarkLogic
npm run deploy

# Run deduplication
npm start
```

## Options

Skip specific steps if needed:

```bash
cd _dist && bash dedupe.sh --skip-identify --skip-cleanup
```

Or limit processing:

```bash
bash dedupe.sh --limit-merge 10
```

## Testing

Load test data:

```bash
npm run test:setup
```

## How It Works

Documents are hashed based on their `instance` element (JSON or XML). Duplicates are merged by keeping the oldest document and removing redundant copies. Supports temporal collections for time-series data.

## Performance

- Processes documents in configurable batches
- Requires 16-32GB RAM for large datasets
- Uses 30GB+ disk space for processing files
- Logs progress to `/tmp/sd_job_data/log.txt`

