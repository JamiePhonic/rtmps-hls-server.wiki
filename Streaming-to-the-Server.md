# To stream to the server

### Using RTMP
- **Stream live RTMP content to:**

  ```
  rtmp://<server ip>:1935/live/<stream_key>
  ```

  where `<stream_key>` is any stream key you specify.

- **Configure [OBS](https://obsproject.com/) to stream content:** <br />
  Go to Settings > Stream, choose the following settings:
  - Service: Custom Streaming Server.
  - Server: `rtmp://<server ip>:1935/live`.
  - Stream key: anything you want, however provided video players assume stream key is `test`

***

### Using RTMPS
**NOTE: RTMPS Support is provided ONLY for testing, or for where you require RTMPS support locally on a non public domain. (i.e. a .loc or .local domain) <br />If you want to stream to the server from across the internet, It's recommended to use NginxProxyMan and add this server as a "Stream Host" and apply SSL to that.**

- **Stream live RTMPS content to:**

  ```
  rtmps://<server ip>:1936/live/<stream_key>
  ```

  where `<stream_key>` is any stream key you specify.

- **Configure [OBS](https://obsproject.com/) to stream content:** <br />
  Go to Settings > Stream, choose the following settings:
  - Service: Custom Streaming Server.
  - Server: `rtmps://<server ip>:1936/live`.
  - Stream key: anything you want, however provided video players assume stream key is `test`

Before you will actually be able to stream to the server over RTMPS, you will first need to install the generated Certificate Authority certificate from <br /> `/your/local/assets/ssl/RTMP-CA.crt` onto your machine, otherwise OBS will treat the certificate presented by the server as invalid and refuse to stream to it. 