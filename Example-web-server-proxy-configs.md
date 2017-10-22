## Lighttpd

The following configuration is similar to what is used on [xyon.k.vu](https://xyon.k.vu/api).
```
$HTTP["host"] =~ "(^|\.)xyon.k.vu$" {
	$HTTP["url"] =~ "^/api" {
		proxy.server = ( 
			"" => (
				"host" => (
					"host" => "127.0.0.1",
					"port" => 3000
				)
			)
		)
	}
}
```