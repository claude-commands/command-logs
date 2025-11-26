---
argument-hint: "<file-or-service> [--errors|--tail]"
description: "Analyze log files for issues and patterns"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Find and analyze log files in the current project.

**Usage:** `/logs <file-or-service> [options]`

**Examples:**

- `/logs` - Find and summarize all logs
- `/logs app.log` - Analyze specific log file
- `/logs --errors` - Show only errors and warnings
- `/logs --tail` - Watch logs in real-time
- `/logs docker` - Analyze Docker container logs

**Workflow:**

1. Find log files or connect to service
2. Parse log format and structure
3. Identify errors and patterns
4. Generate analysis summary
5. Suggest fixes for issues

Proceed with finding log files in the project.

---

**If `$ARGUMENTS` is provided:**

Analyze specified log file or service.

## Configuration

Parse arguments:

- **Target**: File path or service name
- **--errors**: Filter to errors/warnings only
- **--tail**: Follow logs in real-time
- **--since**: Filter by time (e.g., `--since 1h`)
- **--json**: Parse as JSON logs

## Steps

### 1. Find Log Sources

```bash
# Common log file locations
fd -e log -e logs
ls -la logs/ log/ *.log 2>/dev/null

# Docker logs
docker ps --format '{{.Names}}'

# System logs
ls /var/log/*.log 2>/dev/null | head -5
```

### 2. Detect Log Format

Identify format type:

| Format | Pattern | Example |
| ------ | ------- | ------- |
| JSON | `{...}` per line | `{"level":"error","msg":"failed"}` |
| Apache/Nginx | IP + timestamp | `192.168.1.1 - - [15/Jan/2025:10:30:00]` |
| Syslog | Month Day Time | `Jan 15 10:30:00 host app[123]:` |
| Application | Level + timestamp | `2025-01-15 10:30:00 ERROR ...` |

### 3. Parse Log Entries

Extract from each line:

- **Timestamp**: When event occurred
- **Level**: ERROR, WARN, INFO, DEBUG
- **Source**: Service, file, function
- **Message**: Log content
- **Context**: Stack traces, request IDs

### 4. Analyze Patterns

```bash
# Count by log level
grep -oE "(ERROR|WARN|INFO|DEBUG)" app.log | sort | uniq -c | sort -rn

# Find error patterns
grep -i "error\|exception\|failed" app.log | head -20

# Count by hour
grep -oE "[0-9]{2}:[0-9]{2}" app.log | cut -d: -f1 | sort | uniq -c
```

### 5. Identify Issues

Categorize problems:

| Category | Patterns | Priority |
| -------- | -------- | -------- |
| Crashes | panic, fatal, SIGSEGV | Critical |
| Errors | error, exception, failed | High |
| Warnings | warn, deprecated | Medium |
| Slow | timeout, slow, latency | Medium |
| Security | unauthorized, forbidden | High |

### 6. Generate Analysis Report

Example analysis output for `app.log`:

- Period: 2025-01-15 00:00 to 2025-01-15 12:00
- Total Lines: 45,230
- File Size: 12.4 MB

**Summary by Level:**

| Level | Count | Percentage |
| ----- | ----- | ---------- |
| ERROR | 127 | 0.28% |
| WARN | 892 | 1.97% |
| INFO | 42,156 | 93.2% |
| DEBUG | 2,055 | 4.54% |

**Top Errors:**

1. Database Connection Failed (45 occurrences)
   - First seen: 2025-01-15 02:12:34
   - Likely cause: Database server was down
   - Fix: Add connection retry logic

2. Authentication Token Expired (28 occurrences)
   - Pattern: All from same user session
   - Likely cause: Token refresh not working
   - Fix: Review token refresh logic

3. Request Timeout (12 occurrences)
   - Likely cause: Report generation too slow
   - Fix: Add pagination or background processing

**Recommendations:**

1. **Immediate**: Add connection pooling and retry logic for DB
2. **Short-term**: Review auth token refresh implementation
3. **Long-term**: Implement request queue for report generation

### 7. Filter Options

If `--errors`:

```bash
grep -iE "error|exception|fatal|panic|fail" app.log
```

If `--since 1h`:

```bash
# Parse timestamps and filter by time
awk -v cutoff="$(date -d '1 hour ago' '+%Y-%m-%d %H:%M')" \
  '$0 >= cutoff' app.log
```

### 8. Real-time Monitoring

If `--tail`:

```bash
# Follow log file
tail -f app.log

# With filtering
tail -f app.log | grep -iE "error|warn"

# Docker logs
docker logs -f --tail 100 container_name
```

## Log Format Support

| Format | Detection |
| ------ | --------- |
| JSON Lines | `{"` at line start |
| Apache Combined | IP + response code pattern |
| Nginx | Similar to Apache |
| Syslog | Month name at start |
| Docker JSON | `{"log":` pattern |
| Custom | Configurable patterns |

## Output Structure

```markdown
# Log Analysis

## Summary
[Overview stats]

## Error Breakdown
[Categorized errors with counts]

## Top Issues
[Most frequent/critical issues]

## Patterns
[Trends and correlations]

## Recommendations
[Actionable fixes]
```

## Notes

- Large files analyzed in chunks
- Supports gzipped logs (.gz)
- Can correlate across multiple files
- Time-based analysis for trends
- Stack trace grouping for deduplication
