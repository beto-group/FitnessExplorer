---
layout: tag-tree
pageSize: 100
autoLoad: true
---

```datacorejsx
////////////////////////////////////////////////////
///             Viewer Entry Point               ///
////////////////////////////////////////////////////
const activeFile = dc.resolvePath("FITNESS EXPLORER");
const folderPath = activeFile.substring(0, activeFile.lastIndexOf('/'));
const { ContentExplorer } = await dc.require(folderPath + "/src/index.jsx");

return <ContentExplorer />;
```
