## SellerTrade

Inspired by the OpenBazaar project we'll be hacking a server-sided seller p2p network.

Users come via web browser and are randomly redirected to any of the p2p nodes which act as search servers for the entire network and store fronts for their own products.
 
Bitcoin integration will be done using Bitpay, all product listings will be handled in fiat currency (USD). Store owners are required to have a Bitpay API key this means seller anonymity is not a feature of this network, we want to have a distributed product catalog of legal goods only that competes with the likes of Amazon, eBay and Alibaba.
 
All the stores will make a server-based p2p network, on which nodes collaborate to provide product indexing and search.
 
Buyers only need a web browser pointed to [http://seller.trade](http://seller.trade) and a Bitcoin wallet to make purchases.

## TO DO:
- ~~Point DNS records to seller.trade~~.
- ~~Setup lighttpd redirect to lobby server.~~
- ~~Build and run hello-world lobby server using jetty. (jetty-client.jar, jetty-continuation.jar, jetty-http.jar, jetty-io.jar, jetty-security.jar, jetty-server.jar, jetty-servlet.jar, jetty-util.jar, jetty-websocket.jar, servlet-api.jar)~~
- ~~Build Bootstrap-DHT server at `dht.seller.trade` (https://github.com/bittorrent/bootstrap-dht)~~ `(ABORTED, using bittorrent.com's Bootstrap-DHT server)`
- ~~Open firewall port (6881) for Bootstrap-DHT server to accept requests from p2p nodes.~~
- ~~Stores announce themselves at `sha1("hello.seller.trade")`, this key is used to redirect visitors
  to store nodes.~~
- ~~Create a hardcoded list of products.~~
- TOMORROW: Stores load products from a text file initially, if we have time we create a UI for this.
- ~~Stores announce themselves on DHT using `sha1("sellertrade:product:keyword:"+keyword)` for each distinct keyword related to products the stores are selling~~.
- Implement HTTP/JSON Search servlet.
- Stores should serve a search page, and a product page.
- Store nodes respond via rest to search requests on `http://node.com/api/search?q=<keywords>`

- Product search results link to the nodes serving such products.
- Product page lists information about product and BUY link. This page must be served from node selling the product, there's no concept of shopping cart for simplicity.

## Technology Requirements
- Java 1.7 or higher.
- frostwire-jlibtorrent
- One machine hosting Bootstrap DHT server, and HTTP redirector to announced peers.
- Jetty (or any servlet container)

## Future Milestones

- ***Products stored on a database engine of choice***. A seller could have hundreds or thousands of nodes running on the network connected to one or more product database servers. Nodes could be configured to serve search results of their entire catalog or specialized for subsections of products.

- ***Shopping cart***. Given our time constrains, the current solution only allows one product per invoice. If the project is expanded sellers could enhance their product detail pages to lure in shoppers into related products from their catalogs and implement shopping cart features for their nodes.

- ***Comissions***. In order to incentivize good nodes to advertise other store's products, upon product listing a seller could chose to offer a comission for referals. This way we could have nodes just serving search results from other stores.