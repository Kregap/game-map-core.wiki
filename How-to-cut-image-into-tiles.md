To cut image into tiles one can use [Image Magick](https://imagemagick.org/index.php) as describe in [this Stack Overflow discussion](https://stackoverflow.com/questions/9636350/using-imagemagick-how-can-i-slice-up-an-image-into-several-separate-images).

Command
```bash
magick convert image.png -crop 16x14-0-0@ -set filename:index "%[fx:page.y/256]_%[fx:page.x/256]" +repage +adjoin tile-%[filename:index].jpg
```

Commented command
```bash
magick convert \
  image.png \                   # name of the file to be cut
  -crop 16x14-0-0@ \            # <rows>x<columns>-<horizontal padding><vertical padding>@
  -set filename:index "%[fx:page.y/256]_%[fx:page.x/256]" \     # filename index, calculated based on tile pixel origin coordinates
  +repage \
  +adjoin \
  tile-%[filename:index].jpg    # complete name
```