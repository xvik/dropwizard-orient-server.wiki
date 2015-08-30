Orient has three distributions:
* Community edition
* [Enterprise edition](http://orientdb.com/orientdb-enterprise/)
* Workbench

All three are different only in plugins (see plugins folder in distributions):
* Community: studio and lucene
* Enterprise: studio, lucene and orient agent
* Workbench: workbench

Orient agent from enterprise edition is required for sql profiler and workbench application.

Workbench allows you to easily monitor orient server metrics (and before 2.1 workbench was showing profiler data).

Note that enterprise edition is free for development, so you will need it for sql profiler during development.

### Installing ee features into embedded server

You can combine everything in one embedded server simply by putting all plugins in there.

First, [enable dynamic plugins](Orient-plugins).

```yaml
properties:
       - name: plugin.dynamic
         value: true
       - name: plugin.hotReload
         value: false
```

Create `plugins` directory in the configured `files-path` folder.

Copy plugins from [orient distribution](http://orientdb.com/orientdb-enterprise/) into `plugins` folder and they will be installed on server startup.

Note that it's better to [install lucene plugin as dependency](https://github.com/xvik/dropwizard-orient-server#lucene-plugin), because it will be easier for final delivery.