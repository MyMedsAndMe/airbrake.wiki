The Airbrake JavaScript notifier is no longer included as a part of the Airbrake gem as of [v4.0.0](https://github.com/airbrake/airbrake/releases/tag/v4.0.0).

**Please Remove `<%= airbrake_javascript_notifier %>` wherever you have used it upon upgrading to any airbrake version >= v4.0.0**

We recommend you integrate our standalone JavaScript notifier into your frontend code separate from this gem.

**Typical notifier setup looks like:**
```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
<script src="airbrake-shim.js" data-airbrake-project-id="FIXME" data-airbrake-project-key="FIXME" data-airbrake-environment-name="production"></script>
<script src="app.js"></script>
```
Please see the [airbrake/airbrake-js](https://github.com/airbrake/airbrake-js) repo for more instructions and customizations!