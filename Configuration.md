Available options on the configuration file for node-interface:

`pagetitle` is the text you want as a page title. It's displayed on the tab name and at the start of the page.

`pagedesc` can contain anything you want to appear just below the page title on the body.

`autorefresh` sets the time interval the page is going to autorefresh. Change to `0` to disable.

`serverurl` is where the RPC server is. If you are running `litecoind` on the same machine as your web server, don't change this.

`username` is the RPC username as specified in your `litecoin.conf` file.

`password` is the RPC password as specified in your `litecoin.conf` file.

`broadcast` if set to `true`, enables a form you can use to broadcast a raw transaction to the network.