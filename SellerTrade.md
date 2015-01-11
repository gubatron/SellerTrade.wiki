## SellerTrade

Inspired by the OpenBazaar project we'll be hacking a server-sided seller p2p marketplace.

## Why?

Bitcoin has the power to enable the unbanked cash society entrepreneurs to enter a world of global and local electronic commerce. The current state of affairs for e-commerce requires participants to have credit cards, merchant accounts, and pay hefty fees that eliminate the possibility of selling products worth cents (micropayments).

On the other hand, Bitcoin users in developed countries don't have enough outlets to spend their bitcoins. We believe that enabling people to sell things for Bitcoin easily creates a positive cycle on which your Bitcoins become more useful and necessary as they can allow Bitcoin holders to buy more things, which in turn is what makes any currency valuable and useful. The more you can buy, the more Bitcoin you will need, the higher the demand for Bitcoin, and possibly the higher the price.

Think for a second what blogs did for the publishing and writing industries. Blogs are a huge decentralized network of independent nodes we get to find through search engines, links from friends and rss feeds. When you look at Internet powerhouses like Amazon, eBay or even social networks like Facebook, you're looking at centralized marketplaces. 

Amazon and eBay managed to create businesses that couldn't have existed without the internet, they centralized millions of stores and sellers on their platforms putting together what feels like an endless catalog of products no megastore or mall could ever compete with, open 24/7.

Facebook has done the same with what personal pages, blogs, personal photo galleries were for internet savy users 15 years ago, they've centralized, connected and given people tools which have made them an indispensable hub for hundreds of millions of people.

## What if?

Now think for a second what if we could have all of those wordpress blogs connected to a marketplace no central entity owns, what if we could have social network profiles that belonged to us without censorship all connected in a marketplace fashion, what if we could have our own stores all together to achieve the same infinite catalog effect amazon and ebay have, and what if those stores wouldn't suffer from the limitations imposed by our old controlling, limted and inneficient banking systems?

## How do we get there?

We have built a proof of concept for a simple decentralized network of stores. Stores owners can create as many product listings as they can for free, and when they sell their products they don't need to pay third parties for comissions (except for miner fees which are paid by the customers), and best of all, the money from the purchases is instantly available in electronic cash: Bitcoin (forget those 30 day floating periods, or accounts frozen due to changes in marketplace regulations)

Users come via web browser to a website and they are randomly redirected to any of the p2p nodes online which act as search servers for the entire network and store fronts for their own products.
 
Bitcoin integration will be done using Bitpay, all product listings will be created using fiat currency (USD), no need to deal with exchange rates or worry about the Bitcoin price and its volatility. 

Store owners are required to have a Bitpay account API key this means seller anonymity is not a feature of this network, we want to have a distributed product catalog of legal goods only that competes with the likes of Amazon, eBay and Alibaba.
 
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
- ~~Stores announce themselves on DHT using `sha1("sellertrade:product:keyword:"+keyword)` for each distinct keyword related to products the stores are selling.~~
- ~~Implement HTTP/JSON Search servlet.~~
- Create Templating Service.
- Stores should serve a search page, and a product page.
- Product search results link to the nodes serving such products.
- Product page lists information about product and BUY link. This page must be served from node selling the product, there's no concept of shopping cart for simplicity.
- Load product lists on 2 different Bitpay accounts.
- Prepare pitch and demo.

## Technology Requirements
- Java 1.7 or higher.
- frostwire-jlibtorrent
- One machine hosting Bootstrap DHT server, and HTTP redirector to announced peers.
- Jetty (or any servlet container)

## Future Milestones

- ***Products stored on a database engine of choice + Batch Importing***. A seller could have hundreds or thousands of nodes running on the network connected to one or more product database servers. Nodes could be configured to serve search results of their entire catalog or specialized for subsections of products.

- ***Comissions***. In order to incentivize good nodes to advertise other store's products, upon product listing a seller could chose to offer a comission for referals. This way we could have nodes just serving search results from other stores.