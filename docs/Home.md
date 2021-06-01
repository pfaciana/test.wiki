## Table of Contents

### RequestClient

* Classes
  * [Browser](RequestClient_Browser)
  * [Curl](RequestClient_Curl) - extends CurlSession.
  * [CurlBrowser](RequestClient_CurlBrowser) - extends Browser.
  * [CurlMulti](RequestClient_CurlMulti)
  * [CurlSession](RequestClient_CurlSession) - extends CurlBrowser.
  * [CurlSessionManager](RequestClient_CurlSessionManager)

### RequestClient\Request

* Classes
  * [Cookie](RequestClient_Request_Cookie) - Class Cookie
  * [CookieJar](RequestClient_Request_CookieJar)
  * [CurlBrowserOptions](RequestClient_Request_CurlBrowserOptions)
  * [Headers](RequestClient_Request_Headers)
  * [RequestHeaders](RequestClient_Request_RequestHeaders) - extends Headers.
  * [ResponseHeaders](RequestClient_Request_ResponseHeaders) - extends Headers.

* Traits
  * [CurlOptionsTrait](RequestClient_Request_CurlOptionsTrait)
  * [CurlProxyTrait](RequestClient_Request_CurlProxyTrait)
  * [EnvironmentTrait](RequestClient_Request_EnvironmentTrait)
  * [QueryTrait](RequestClient_Request_QueryTrait)
  * [StatusHelpersTrait](RequestClient_Request_StatusHelpersTrait)
  * [UserAgentTrait](RequestClient_Request_UserAgentTrait)