## General Usage
In general, the Sony-provided TV API follows the below structure:

```
http://<ip address>/sony/<service>
```

```
{
	"method": "<method>",
	"version": "1.0",
	"id": 1,
	"params": [{<param(s)>}]
}
```

## Changing Input
To change input, a param must be passed with a content as follows:
```
'extInput:' + kind + '?port=' + port;
```