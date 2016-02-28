###index.html
* načtení všech externích javascriptových bloků
* načtení vlastního fontu
* redirect na https verzi stránky

```HTML
<!DOCTYPE html>

<html>
  <head>
    <meta charset="utf-8" />
    <title>Gumple Rush</title>
    <link href="css/master.css" rel="stylesheet" charset="utf-8">
    <link href='https://fonts.googleapis.com/css?family=Press+Start+2P' rel='stylesheet'>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">

    <script>
      var host = "tajnymag.github.io";
      if ((host == window.location.host) && (window.location.protocol != "https:"))
      window.location.protocol = "https";
    </script>

    <script src="js/variables.js" charset="utf-8" async></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/phaser/2.4.6/phaser.js" charset="utf-8"></script>
    <script src="js/states/boot.js" charset="utf-8"></script>
    <script src="js/states/preload.js" charset="utf-8"></script>
    <script src="js/states/gympl_level.js" charset="utf-8"></script>

  </head>
  <body>
    <h1>Gümple Rush</h1>
    <div id="hra"></div>
    <script src="js/main.js"></script>
    <script src="js/ostatni.js"></script>
  </body>
</html>
```