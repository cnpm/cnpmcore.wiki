## Performance

### reports

- [v4.18.0](https://github.com/cnpm/cnpmcore/blob/profiler-4.18.0/benchmark/profiler-4.18.0/FINAL_REPORT.md), cpuprofile came from https://registry.npmmirror.com/
- [v4.16.2](https://github.com/cnpm/cnpmcore/blob/profiler-20251218-4.16.2/benchmark/profiler-4.16.2/REPORT.md), cpuprofile came from https://r.cnpmjs.org/
- [v4.16.0](https://github.com/cnpm/cnpmcore/blob/profiler-20251213-4.16.0/benchmark/profiler-4.16.0/REPORT.md), cpuprofile came from https://r.cnpmjs.org/
- [v4.14.0](https://github.com/cnpm/cnpmcore/blob/profiler-20251209-4.14.0/benchmark/profiler-4.14.0/ANALYSIS-REPORT.md), cpuprofile came from https://registry.npmmirror.com/
- [v4.14.0](https://github.com/cnpm/cnpmcore/blob/profiler-20251207/benchmark/profiler-20251207/FINAL-ANALYSIS-REPORT.md), cpuprofile came from https://r.cnpmjs.org/
- [v4.12.0](https://github.com/cnpm/cnpmcore/blob/profiler-20251208-4.12.0/benchmark/profiler-4.12.0/REPORT.md), cpuprofile came from https://registry.npmmirror.com/
  - action: https://github.com/cyjake/leoric/issues/444

### Claude Code Prompts

> shared by [@elrrrrrrr](https://github.com/elrrrrrrr) https://github.com/cnpm/cnpmcore/issues/900

```md
1. Try to analyze the cpuprofile files under ~/Downloads/cnpmcore/4.18.0/
2. My project code is in ~/git/github.com/cnpm/cnpmcore, please help me analyze it
3. Including the call relationship diagram between the hotspot code
4. Save the analysis scripts that may be used and the final report to ~/git/github.com/cnpm/cnpmcore/benchmark/profiler-4.18.0 directory

**Review and understand the current implementation status with your subagent**, or your context will quickly become exhausted.
Create a plan to achieve this with your ultrathink.
```

More details, like "Application Code → Bone Hotspot Call Relationship Diagram"

```md
Can we find a call relationship diagram between the application layer code and the Bone hotspot code?
Can we find a call relationship diagram between the hotspot code?
```

## Admin

- Emergency delete specified package version

```bash
curl -X DELETE -v "https://{registry}/{package}/-/{package}-{version}.tgz/-rev/undefined" \
  -H "Authorization: Bearer {token}" \
  -H "npm-command: unpublish" \
  -H "user-agent: npm/10.0.0"

// should be json response
{"ok":true}
```

example for registry.npmmirror.com

```bash
curl -X DELETE -v "https://registry.npmmirror.com/{package}/-/{package}-{version}.tgz/-rev/undefined" \
  -H "Authorization: Bearer {token}" \
  -H "npm-command: unpublish" \
  -H "user-agent: npm/10.0.0"
```