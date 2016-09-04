### Stylesheet

This document is a list of code conventions to be used at AgeOfInternet project.

### 1. Naming

**1.1** Use camelCase for variables names, objects, methods and parameters.

``` Java

	//good examples
	private int playerDeadTime;
	public Player player;
	publico void resetGame;

    //bad examples
	int pp;
	boolean shouldrender;
```

**1.2** Use PascalCase for Class names and interfaces.

``` Java

	//good examples
	public Class GameApplet;

    //bad examples
	public Class Resourcerecipe;

```

**1.3** Use camelCase for packages names.

``` Java

    //good example
	com.mojang.ld22.entity;

    //bad example
	com.mojang.ld22.Sound;
```
**1.4** Use SCREAMING_SNAKE_CASE for constant names;

``` Java

    //good example
	public static final int HEIGHT;

    //bad example
	public final String name;

```
**1.5** The method name should represent what it does, using a verb.

``` Java

    //good example
	public void resetGame();

    //bad example
	public void overlay();

```

**1.6** Use meaningful names to naming attributes. Abbreviations should not be used.

``` Java

    //good example
	public void resetGame();

    //bad example
	public void overlay();

```

**1.7** There should be no names with just one character. Except the character i in loopings.

``` Java

    //good example
	public int[] pixels;

    //bad example
	public final int w;
```

### 2.Formatting

**2.1** Use hard tab (4 size) to indent.

``` Java

	//good example
	public void clear(int color) {
		for (int i = 0; i < pixels.length; i++)
			pixels[i] = color;
	}

    //bad example
	public void setOffset(int xOffset, int yOffset) {
	this.xOffset = xOffset;
	this.yOffset = yOffset;
	}

```

**2.2** Use a blank line to separate logical groups.

``` Java

    //good example
		public void render(int xp, int yp, int tile, int colors, int bits) {
			xp -= xOffset;
			yp -= yOffset;
			boolean mirrorX = (bits & BIT_MIRROR_X) > 0;
			boolean mirrorY = (bits & BIT_MIRROR_Y) > 0;

			int xTile = tile % 32;
			int yTile = tile / 32;
			int toffs = xTile * 8 + yTile * 8 * sheet.width;

			for (int y = 0; y < 8; y++) {
				int ys = y;
				if (mirrorY) ys = 7 - y;
				if (y + yp < 0 || y + yp >= h) continue;
				for (int x = 0; x < 8; x++) {
					if (x + xp < 0 || x + xp >= w) continue;

					int xs = x;
					if (mirrorX) xs = 7 - x;
					int col = (colors >> (sheet.pixels[xs + ys * sheet.width + toffs] * 8)) & 255;
					if (col < 255) pixels[(x + xp) + (y + yp) * w] = col;
				}
			}
		}


    //bad example
		public void renderLight(int x, int y, int r) {
			x -= xOffset;
			y -= yOffset;
			int x0 = x - r;
			int x1 = x + r;
			int y0 = y - r;
			int y1 = y + r;

			if (x0 < 0) x0 = 0;
			if (y0 < 0) y0 = 0;
			if (x1 > w) x1 = w;
			if (y1 > h) y1 = h;
			for (int yy = y0; yy < y1; yy++) {
				int yd = yy - y;
				yd = yd * yd;
				for (int xx = x0; xx < x1; xx++) {
					int xd = xx - x;
					int dist = xd * xd + yd;
					if (dist <= r * r) {
						int br = 255 - dist * 255 / (r * r);
						if (pixels[xx + yy * w] < br) pixels[xx + yy * w] = br;
					}
				}
			}
		}
```

**2.3** Lines should have less than 100 characters.

``` Java

    //good example
		public void renderBackground() { for (int yt = yScroll >> 3; yt <= (yScroll + h) >> 3; yt++) { int yp = yt * 8 - yScroll; for (int xt = xScroll >> 3; xt <= (xScroll + w) >> 3; xt++) { int xp = xt * 8 - xScroll; int ti = (xt & (MAP_WIDTH_MASK)) + (yt & (MAP_WIDTH_MASK)) * MAP_WIDTH; render(xp, yp, tiles[ti], colors[ti], databits[ti]); } }
		for (int i = 0; i < sprites.size(); i++) { Sprite s = sprites.get(i); render(s.x, s.y, s.img, s.col, s.bits); } sprites.clear(); }


    //bad example
		public void renderBackground() { for (int yt = yScroll >> 3; yt <= (yScroll + h) >> 3; yt++) { int yp = yt * 8 - yScroll; for (int xt = xScroll >> 3; xt <= (xScroll + w) >> 3; xt++) { int xp = xt * 8 - xScroll; int ti = (xt & (MAP_WIDTH_MASK)) + (yt & (MAP_WIDTH_MASK)) * MAP_WIDTH; render(xp, yp, tiles[ti], colors[ti], databits[ti]); } }
	 	for (int i = 0; i < sprites.size(); i++) { Sprite s = sprites.get(i); render(s.x, s.y, s.img, s.col, s.bits); } sprites.clear(); }

```

**2.4** The opening brace must be in front of the parameters, loops or conditionals (one space), and the close brace must be in a line behind the code.

```Java

    //good example
		public void clear(int color) {
			for (int i = 0; i < pixels.length; i++)
				pixels[i] = color;
			}

    //bad example
		public void setOffset(int xOffset, int yOffset)
		{
			this.xOffset = xOffset;
			this.yOffset = yOffset;
		}
```

**2.5** In loops, there should be one space after semicolons.

```Java

    //good example
		for (int x = 0; x < w; x++) {
			if (oPixels[i] / 10 <= dither[((x + xa) & 3) + ((y + ya) & 3) * 4]) pixels[i] = 0;
			i++;
		}

    //bad example
	for (int xx=x0;xx<x1;xx++) {
		int xd = xx - x;
		int dist = xd * xd + yd;
		if (dist <= r * r) {
			int br = 255 - dist * 255 / (r * r);
			if (pixels[xx + yy * w] < br) pixels[xx + yy * w] = br;
		}
	}

```

**2.6** Use spaces around operators, comparators, = , : and ?.

``` Java

    //good example
		int x0 = x - r;

    //bad example
		x-=xOffset;
```

**2.7** Do not use spaces before the symbols , ) ] and after the symbols ( [.

``` Java

    //good example
		for (int yy = y0; yy < y1; yy++);

    //bad example
		for ( int y = 0; y < 8; y++ );
```

#### 3. Comments

**3.1** Comments must start with a capital letter and finish with a final point, and they should be written in English .

    //good example
    //This method verify the player's move.

    //bad example
    //this method verify the player's move

**3.2** There should be a space between the comment symbol and the first word.

    //good example
    // This method starts the game.

    //bad example
    //This method starts the game.

3.3 Comments with one line should be start with "//".

    //good example
    // This method verify the player's points.

    //bad example
    /* This method verify the player's points.*/

3.4 Comments with two or more lines should be start with "/*" and end with "*/"

    //good example
    /* This method checks if the player died,
    and returns the number of remaining lives.*/

    //bad example
    // This method checks if the player died,
    // and returns the number of remaining lives.

### 4. Headers

**4.1** All files must have a header.

**4.2** Must be written in the first lines of the class.

**4.3** The header should contain objective of the class, date and author of the last modification.

    //good example
    /*
    * Objective: Main class application.
    * Last Modification: 15/08/2016.
    * Modifier: Caio Felipe Dias Nunes.
    */

    //bad example
    /*
    * Objective: Main class application.
    */
