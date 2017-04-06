* The link below can be put on the favorites bar to add links to Bookmarx:

    `javascript:void(open('https://example.com/bookmarx/add?url='+escape(document.location)+'&title='+escape(document.title),'bookmarx','width=770,height=300,scrollbars=1,resizable=1'));`

* Under the env/dev and env/prod folders there should be a resource folder with a config.edn file. Here is an example of the config.edn file:

    ```
    {:user "user"
     :database 1
     :private-key "auth_privkey.pem"
     :public-key "auth_pubkey.pem"
     :pass-phrase "mypassphrase"
     :prefix "/bookmarx"
     :new-hours 168
     :last-visited-hours 168
     :auth-token-hours 8766
     :cache-refresh-hours 8766
     :log-config {:level :debug
                  :fname "bookmarx.log"}}
