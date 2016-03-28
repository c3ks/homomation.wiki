1. Create a device in Webapp.
2. Copy ID and Secret into your script.
3. Sending Data to the script by (should be prebuild in default scripts):

`/devices/:id/measurements`

```
{ 
  secret: 'Your secret key',
  measurement: {
    data: 'Your data'
  }
}
```