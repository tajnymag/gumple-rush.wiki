#Obsah
* [index.html](#indexhtml-)
* [main.js](#mainjs-)
* [boot.js](#bootjs-)
* [preload.js](#preloadjs-)
* [gumpl_level.js](#gumpl_leveljs-)

###index.html <a id="index"></a>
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

###main.js <a id="main"></a>
* vytvoření objektu hry (rozlišení, metoda renderování, umístění hry v DOM, antialiasing)
* zaregistrování jednotlivých stádií hry
```JavaScript
var GumpleRush = GumpleRush || {};

GumpleRush.game = new Phaser.Game(720, 405, Phaser.AUTO, "hra", null, false, false);
GumpleRush.game.state.add("Boot", GumpleRush.Boot);
GumpleRush.game.state.add("Preload", GumpleRush.Preload);
GumpleRush.game.state.add("Menu", GumpleRush.Menu);
GumpleRush.game.state.add("Gympl", GumpleRush.Gympl);

GumpleRush.game.state.start("Boot");
```
###boot.js <a id="boot"></a>
* načtení fyzikálního enginu
* nastavení způsobu vykreslování
```JavaScript
var GumpleRush = GumpleRush || {};

GumpleRush.Boot = function() {};

GumpleRush.Boot.prototype = {

  preload: function() {
  },
  create: function() {
    //barva pozadí
    this.game.stage.backgroundColor = "#14e4eb";
    //zarovnání
    this.scale.scaleMode = Phaser.ScaleManager.SHOW_ALL;
    this.scale.fullScreenScaleMode = Phaser.ScaleManager.SHOW_ALL;

    this.scale.pageAlignHorizontally = true;
    this.scale.pageAlignVertically = true;
    //this.scale.setScreenSize(true);

    //fyzikální engine
    this.game.physics.startSystem(Phaser.Physics.ARCADE);
    //spuštění stateu Preload
    this.state.start("Preload");
  }
};
```

###preload.js <a id="preload"></a>
* zobrazení načítací obrazovky
* načtení obrazových a zvukových prvků hry
* může obsahovat načítací pruh
```JavaScript
var GumpleRush = GumpleRush || {};

GumpleRush.Preload = function() {};
GumpleRush.Preload.prototype = {
	preload: function() {
		//načítací obrazovka
		this.nacitaci_zprava = this.game.add.text(this.game.world.centerX, this.game.world.centerY, "Gümple Rush se načítá...", {
			font: "16px Press Start 2P",
			fill: "#000000",
			align: "center"
		});
		this.nacitaci_zprava.anchor.setTo(0.5, 0.5);

		//načtení textur a map
		this.load.spritesheet("ruza", "assets/postavy/ruza.png", 20, 24);
		this.load.spritesheet("vlasta", "assets/postavy/Vlasta.png", 15, 26);
		this.game.load.tilemap("gymplik", "assets/gumple/gymplik_one.json", null, Phaser.Tilemap.TILED_JSON);
		this.load.image("textury", "assets/gumple/sady_dlazdic/final_version.png");

		//načtení zvuků
		this.game.load.audio("gaudeamus", "assets/gaudeamus.ogg");
	},
	create: function() {
		this.state.start("Gympl");
	}
};
```

###gumpl_level.js <a id="gumpl_level"></a>
* vlastní hratelný level Gymnázia
* načtení dlaždicové mapy
* nastavení kolize pro specifické dlaždice
* stvoření hráče
* přidání animací
* nastavení fyzikálních vlastností světa
* vytvoření objektu wasd a cursors ke snadnější manipulaci s ovládacími prvky
```JavaScript
var GumpleRush = GumpleRush || {};
var hrac = hrac || {};

GumpleRush.Gympl = function() {};
GumpleRush.Gympl.prototype = {

  preload: function() {
    this.time.advancedTiming = true;
  },
  create: function() {
    this.mapa = this.game.add.tilemap("gymplik");
    this.game.stage.backgroundColor = "#0b7cb4";
    this.mapa.addTilesetImage("final_version", "textury");

    this.vzhled = this.mapa.createLayer("vzhled");
    this.kolize = this.mapa.createLayer("kolize");
    this.mapa.setCollisionBetween(1, 100000, true, "kolize");
    this.game.world.setBounds(0, 0, 1200, 720);

    this.seznam_dlazdic_vzhledu = this.vzhled.getTiles(0, 0, this.game.world.width, this.game.world.height);
    for (var i = 0; i < this.seznam_dlazdic_vzhledu.length; i++) {
      if (this.seznam_dlazdic_vzhledu[i].index == 49 || this.seznam_dlazdic_vzhledu[i].index == 48) {
        this.seznam_dlazdic_vzhledu[i].setCollision(false, false, true, false); // left, right, top, bottom
      }
    }
    this.seznam_dlazdic_kolize = this.kolize.getTiles(0, 0, this.game.world.width, this.game.world.height);
    for (var i = 0; i < this.seznam_dlazdic_kolize.length; i++) {
      if (this.seznam_dlazdic_kolize[i].index == 18) {
        this.seznam_dlazdic_kolize[i].setCollision(false, false, true, false); // left, right, top, bottom
      }
    }

    this.hrac = this.add.sprite(300, 600, "ruza");
    this.game.physics.arcade.enable(this.hrac);
    this.hrac.body.gravity.y = 1000;
    this.hrac.animations.add("beh", [2, 3], 5, true);
    this.hrac.animations.add("klid", [0, 4], 1, true);
    this.hrac.animations.add("skrceni", [4, 4], 1, true);

    this.game.camera.follow(this.hrac);

    this.cursors = this.game.input.keyboard.createCursorKeys();
    this.wasd = {
      up: this.game.input.keyboard.addKey(Phaser.Keyboard.W),
      down: this.game.input.keyboard.addKey(Phaser.Keyboard.S),
      left: this.game.input.keyboard.addKey(Phaser.Keyboard.A),
      right: this.game.input.keyboard.addKey(Phaser.Keyboard.D),
    };
```

* stvoření nehratelné postavy
* spuštění smyčky hudby
* update smyčka starající se živě o kolize a detekci stlačení kláves
```JavaScript
    this.vlasta = this.add.sprite(500, 600, "vlasta");
    this.game.physics.arcade.enable(this.vlasta);
    this.vlasta.body.gravity.y = 1000;
    this.vlasta.animations.add("beh", [0, 1], 5, true);
    this.vlasta.animations.play("beh");

    this.gaudeamus = this.game.add.audio("gaudeamus");
    this.gaudeamus.volume = 1;
    this.gaudeamus.loop = true;
    this.gaudeamus.play();
  },
  update: function() {
    this.game.physics.arcade.collide(this.hrac, this.kolize);
    this.game.physics.arcade.collide(this.hrac, this.vzhled);
    this.game.physics.arcade.collide(this.vlasta, this.kolize);

    this.hrac.body.drag.x = 5000;

    if (this.wasd.up.isDown && this.hrac.body.blocked.down || this.cursors.up.isDown && this.hrac.body.blocked.down) {
      this.hrac.body.velocity.y = -300;
    }
    if (this.cursors.right.isDown || this.wasd.right.isDown) {
      this.hrac.body.velocity.x = 500;
      this.hrac.animations.play("beh");
    } else if (this.cursors.left.isDown || this.wasd.left.isDown) {
      this.hrac.body.velocity.x = -500;
      this.hrac.animations.play("beh");
    } else if (this.wasd.down.isDown && this.hrac.body.blocked.down || this.cursors.down.isDown && this.hrac.body.blocked.down) {
      this.hrac.animations.play("skrceni");
    } else {
      this.hrac.animations.play("klid");
    }
  },

  render: function() {
    this.game.debug.text(this.game.time.fps || 'neviem', 10, 10, "#1ec133", "Press Start 2P");
  }
};
```
