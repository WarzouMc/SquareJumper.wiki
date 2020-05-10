# Version : [v_a20w19s-a 0.1.0](https://github.com/WarzouMc/SquareJumper/commit/4fd8f51e60268314a9bcb62b56077000ae4712f0) (alpha) :
## Come at : 10/05/20 13:00
### Update note :

* **Add** :
1. Launcher
2. Launcher, installer
3. Screen -> Menu / DeadScreen / WinScreen
4. WinBlock
5. Jump sounds
6. Death

# Version : [v_a20w18s-a](https://github.com/WarzouMc/SquareJumper/commit/8921f46fd92c3db419ad858ca4ce20c4622e260b) (alpha) :
## Come at : 28/04/20 23:14
### Update note :
* **Work in progress** :
1. Sound by level

* **Add** :
1. Background (with parallax)
2. Exe build
3. Auto background reconnect

* **Bug fix** :
1. Launcher
2. Game over
3. Start screen
4. Jump charge / power

* **Forecast** :
1. Bad landing on block

# Version : [v_a20w14s-a](https://github.com/WarzouMc/SquareJumper/commit/71c08a2ee63dc019f89b7c58f9743991e52afa29) (alpha) :
## Come at : 30/03/20 20:10
### Update note :
* **Work in progress** :
1. Player jump
2. Player auto down
3. Collisions types

* **Add** :
1. Player jump methods
2. Jump function (polygonal function (a = 0.5 ; b = 4 ; c = 8) multiplied by `power` variable, and add 1 for a smooth curve)
3. Player auto down methods
4. Area around Player for load block

* **Forecast** :
1. Auto down and Player jump ending
2. Background
3. Game over

* **Bug fix** :
1. Player pop and depop fix
2. Someone collision fix
3. Acceleration of the game fix
4. Jump fix

# Version : [v_a20w11s-b](https://github.com/WarzouMc/SquareJumper/commit/cafdfc516de34c4002b19194b667f8253d32307b) (alpha) :
## Come at : 13/03/20 21:20
### Update note :
* **Work in progress** :
1. Collision, someone bug want a fix
2. Collision body method (no `def`)

* **Add** :
1. Collision method (no `def`)

* **Forecast** (for the v_a20w12s-a/b ?):
1. Block pop bug for collision functioning
2. Player jump
3. Terrain `y` management

* **Bug fix** :
1. Collision not found when player go down : fix

# Version : [v_a20w11s-a](https://github.com/WarzouMc/SquareJumper/commit/95eb110648a55010e4f38dca1fe947f2f2f9a865) (alpha) :
## Come at : 10/03/20 00:44
### Update note :
* **Work in progress** :

1. Collision -> from v_a20w10s-a : partial operation

* **No lag objective** :

1. Auto useless terrain remover

* **Bug fix** :
1. Useless terrain bad condition fix
2. first void block for `x` location fix
3. Location some bug fix

* **Add** :
1. get_block_location (get the location from the box : 50px by 50px)
2. teleport (in IMaterial)
3. set_position (in IMaterial)
-> some add but not really important