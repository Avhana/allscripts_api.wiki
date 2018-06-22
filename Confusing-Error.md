If you try to use the save order function and you get this error

`AllscriptsApi::MagicError: Cannot insert the value NULL into column 'OrderType', table 'Works.dbo.WIPOrder'; column does not allow nulls. INSERT fails.
Failed Inserting WIPOrder`

You should check the dictionary id you are using, it likely means you are using the wrong dictionary id (or order id). 