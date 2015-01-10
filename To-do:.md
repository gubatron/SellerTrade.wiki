== TO DO:

- Build Bootstrap-DHT server at dht.seller.trade (https://github.com/bittorrent/bootstrap-dht)
- Create a hardcoded list of products.
- Stores announce themselves at `sha1("hello.seller.trade")`, this key is used to redirect visitors
  to store nodes.
- Stores announce themselves on `sha1("keyword")` for each distinct keyword related to products the stores are selling.
- Stores should serve a search page, and a product page.
- Store nodes respond via rest to search requests on `http://node.com/api/search?q=<keywords>`
- Stores load products from a text file initially, if we have time we create a UI for this.
- Product search results link to the nodes serving such products.
- Product page lists information about product and BUY link. This page must be served from node selling the product, there's no concept of shopping cart for simplicity.

== Technology Requirements

- frostwire-jlibtorrent
- One machine hosting Bootstrap DHT server, and HTTP redirector to announced peers.
- Jetty (or any servlet container)
