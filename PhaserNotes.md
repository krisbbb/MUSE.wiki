* New Game
  * create - TileMap
* New Scene
  * New static base layer - use data - groundLayer
  * New dynamic layer from ...phaser-3-tilemaps-3...

    // Creating a blank tilemap with dimensions matching the dungeon
    const map = this.make.tilemap({
      tileWidth: 48,
      tileHeight: 48,
      width: this.dungeon.width,
      height: this.dungeon.height
    });
    const tileset = map.addTilesetImage("tiles", null, 48, 48, 1, 2); // 1px margin, 2px spacing
    this.groundLayer = map.createBlankDynamicLayer("Ground", tileset); // Wall & floor
    this.stuffLayer = map.createBlankDynamicLayer("Stuff", tileset); // Chest, stairs, etc.

* Add Shape
  * Add to dynamic layer - items, actors, player
* User events
  * this.input.keyboard.on('keydown_A', function (event) {


* Phaser examples:
  * https://www.mikewesthad.com/blog.html
  * https://gamedevacademy.org/create-a-basic-multiplayer-game-in-phaser-3-with-socket-io-part-1/
  * https://medium.freecodecamp.org/how-to-build-a-simple-game-in-the-browser-with-phaser-3-and-typescript-bdc94719135
  * https://gamedevacademy.org/phaser-rpg-tutorial/
  * https://itnext.io/modular-game-worlds-in-phaser-3-tilemaps-3-procedural-dungeon-3bc19b841cd
  * https://phaser.io/tutorials/how-to-use-phaser-with-typescript
  * https://phaser.io/news/2018/03/five-nations
  * https://github.com/mbasso/spaceSurvival
  * https://github.com/tlmader/theodoric

* [[PhaserExperimentingNotes]]