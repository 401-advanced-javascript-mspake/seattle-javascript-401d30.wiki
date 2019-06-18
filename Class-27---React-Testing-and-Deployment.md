**Shallow rendering** - to test a single component  
**Static rendering** - generates static html that can then be analyzed  
**Full rendering** - actually mounts the components in a DOM  
**Snapshot testing** - compares current code to a snapshot of working code.  
Snapshot Best Practices:  
* Treat snapshots as code - commit, update, etc...  
* Tests should be deterministic - should not rely on anything browser specific or regularly changeable (ie: mock Date.now() so that it's a consistent value for testing.  
* Use descriptive snapshot names  
