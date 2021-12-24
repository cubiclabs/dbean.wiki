Configuration options are passed into the db() component when it is initialised. Default settings are:

| Attribute | Default | Notes |
| :-------- | :------ | :---- |
| schemas | `{}` | Struct detailing one or more database schemas to use. See below for more details on defining a schema. |
| schemaPath | | The path at which to save our generated definition files. By default, these will get saved to the 'schemas' folder within DBean. |
| modelPath | `"/models/"` | The path/s to use when scanning for bean configuration files when set to use 'model' directories for each one. Use an array to specify multiple paths. |
| beanConfigPath | `[ "/models/beanConfigs/", "[model]" ]` | The path/s to use when scanning for bean configuration files. This will look for files within the specified directories. If `[model]` is used, this will look for bean directories within the specified `modelPath`. |
| tablePrefix | "tbl_" | A default prefix used on tables within the database/s. You can exclude this from your bean names. |
| isDefaultDateUTC | `false` | Set to `true` to set default date values used within beans to be UTC. |
| allowMultiQueries | `true` | Set to false if you database connections does not support multiple queries. |

For example:
```
db = new db({
	schemas: {
		default: "test"
	},
	schemaPath: "/sample/schemas/",
	beanConfigPath: [
		"/sample/models/beanConfigs/"
	]
});
```

This can (and probably should) be used as a singleton within your application.

## What are schemas
Schemas should be though of as aliases for datasources that you have available in your application.

You should define a 'default' datasource as your primary database. This is done in the configuration like so:
```
{
	schemas: {
		default: "[your DSN]"
	}
}
```