To replace sensitive information sent to the Airbrake service with `[FILTERED]` use one of these approaches:

### Blacklist filters
Data which is defined in blacklist filters will be replaced with `[FILTERED]`
<hr/>
##### Where will filters be applied?

`params`, `sessions` and `cgi_data`  
<hr/>  
##### What is in the default list of blacklist filters?
`["password", "password_confirmation"]`  

These are in the `config.params_filters` array in your Airbrake initialization file (`airbrake.rb`).
<hr/>
##### How to override or add to the default filter list? 
(In your `airbrake.rb` file)

###### Ignore default list and don't filter anything
     
`config.params_filters = []`

###### Use strings, symbols or regular expressions
     
`config.params_filters << [:foo, /bar/, "credit_card"]`

###### Only filter "credit_card" and ignore default list
     
`config.params_filters = ["credit_card"]`

###### Filter "credit_card" and other params from default list
     
`config.params_filters << "credit_card"`
 


### Whitelist filters
All data which is not defined in whitelist filters will be replaced with `[FILTERED]`
 - Applies to?
 
 `params`, `sessions` and `cgi_data`
 - Which are default?
 
 `[]`

 By default, all params are whitelisted
 

 - How to use them?
 
     (In your `airbrake.rb` file)

     - Filter everything except "username"
     
     `config.params_whitelist_filters = ["username"]`

     - Filter everything except "good_to_go"
     
     `config.params_whitelist_filters << "good_to_go"`
 
     - Use strings, symbols or regular expressions
     
     `config.params_whitelist_filters << [:foo, /bar/, "visible"]`



Note that, when rescuing exceptions within an ActionController method, airbrake will reuse filters specified by #filter_parameter_logging.