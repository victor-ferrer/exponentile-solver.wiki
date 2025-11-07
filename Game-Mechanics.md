The game is played on an 8x8 board by swapping contiguous tiles. When three or more tiles with the same value line up, they combine into a single tile bearing the next power of two (2, 4, 8, 16, ...).

![Current Board status](https://github.com/victor-ferrer/exponentile-solver/raw/master/docs/ui_board.PNG)

The game becomes harder as more numbers appear on the board, making it increasingly difficult to line up 3 or more tiles with the same value.

### Group Detection

The engine scans for matching tiles both horizontally and vertically:
- Groups must contain **3 or more** contiguous tiles with the same value
- Both horizontal and vertical runs are detected and combined if they form a cross/plus shape
- The center tile is counted only once when both runs exist

**Example:**
```
Row 7: [16, 16, 16, 16, 8, 2, 2, 2]
- Positions (7,0) through (7,3): 4-tile group of 16s
- Positions (7,5) through (7,7): 3-tile group of 2s
```

### Group Merging

When a valid group is formed after a swap:
1. The **moved tile** (the tile that was swapped to create the group) is upgraded to the next power of 2
2. All other tiles in the group are dropped and replaced with random tiles (values: 2, 4, 8, 16, or 32)
3. **Score** is calculated as: `currentValue × groupSize`

**Example:**
- Group of 4 tiles with value 16 at positions (7,0), (7,1), (7,2), (7,3)
- Moving tile from (7,3) to (7,2) creates the group
- The moved tile at (7,2) becomes 32
- Other 3 tiles are dropped and replaced
- Score: 16 × 4 = 64 points
