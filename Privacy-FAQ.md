AnonymousOverflow allows you to browse StackOverflow in privacy by proxying requests between you and StackOverflow servers.

# FAQ

## Does StackOverflow ever see my IP address or other browser metadata?

No. This is because AnonymousOverflow fetches thread data for you and processes it on the server-side. StackOverflow will see that the instance server requested data about the thread, but they will not be able to know who requested it. If there are multiple users using the same instance, the chances of finding out who requested what becomes even lower.

## Do third-parties ever see my IP address or other browser metadata?

It depends. Unfortunately, proxying images is not very easy because StackOverflow doesn't provide a centralized image hosting service. If images were to be proxied, the proxy endpoint would have to be open to anyone, and that could open the door to potential abuse.

However, if you would like to prevent all third-party image connections, you can use the image toggle to block all automatic loading.

NOTE 2023/2/2: A solution has been found and will be implemented soon.

## Does AnonymousOverflow collect my IP address or other browser metadata?

IP addresses and other browser metadata are never written to disk or stored by the app.

IP addresses are stored ephemerally in memory without relation to browsing habits or other browser data to enforce an anti-scraping ratelimit, but they are deleted after your last request to the server. They are also discarded after the server is shutdown or restarted.

While AnonymousOverflow itself doesn't store any information about visitors, the instance owner may log this data. You should ask your instance owner for more details regarding privacy practices or host your own if it is a serious concern.