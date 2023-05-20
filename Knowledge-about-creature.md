The meaning of Knowledge about creatures is stored in a block called [Knowledge2]. It looks something like this:
```
Array="47,1091,180,455,542,790,0,665"
```

The entries in this list are presented in the following format:
```
Array="c1,v1,c2,v2,c3,v3..."
```
Here, c1 represents the creature's ID, and v1 represents the amount of experience, which in the game is translated into the format S A B C D E F.

S >= 10000

It's important to note that the double quotation marks (") are crucial because the game expects them. If single quotation marks (') are used, it will result in a game crash during file loading.