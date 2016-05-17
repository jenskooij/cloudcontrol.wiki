# CLI usage
Cloud Control framework is compatible with usage from the command line interface (CLI).
Just run the index.php script from the command line. Any arguments passed, will be used to form the request uri, so the regular sitemap applies to the execution. Below is an example:
```
cd cloudcontol/www/
php index.php my arguments
```
This will be parsed the same as visiting from a browser with the following uri: `/path/to/cloudcontrol/my/arguments`

An example use case for the CLI would be for cron jobs to handle certain tasks in the background.