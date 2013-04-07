## v4.2
The v4.2 release is right around the corner. It will finally stabilize on the OAuth 2 API and take the "preview" tag off the NuGet packages.  We've branched off v4.2 branch from master to see this to completion.

# v5.0

v5.0 planning is beginning. As the plans are now, here are the highlights:
* API breaking changes allowed.
* Portable class library, targeting .NET 4.5, Windows Phone 8 and Windows Store apps ( **at risk** )
* Greatly simplified OAuth 1 consumer API
* Switch to C# 5 Async style methods to increase scalability of high traffic servers.
* Switch all HTTP traffic from DNOA to use HttpClient instead of HttpWebRequest, and use HttpRequestMessage instead of HttpRequestBase as the common element of describing an incoming request.
* Possible use of MEF for composing extensions, etc.
* Removal of all web.config options in favor of only programmatic configuration. (May be required by target platform not including config section types.)
* Removal of all dependencies on Microsoft Code Contracts.
* More unit testable (by virtue of `HttpClient` use, full programmatic configurability, etc.)
