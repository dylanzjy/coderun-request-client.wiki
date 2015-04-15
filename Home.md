Welcome to the coderun-request-client wiki!

`func (c *Client) do(method, path string, data interface{}, forceJSON bool) ([]byte, int, error){}`

Parameter:

     method   http请求方法

     path     restful api

     data     请求数据

     forceJSON bool型是否以JSON格式传输数据

Return:

     byte[]型json数据

     返回状态

     error