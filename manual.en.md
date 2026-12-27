[ภาษาไทย](manual.th.md)

# imagebox user manual

For imagebox 0.2.0 on Windows. imagebox is a free floating board on your desktop for reference images, links and videos.

## 1. Install

1. Download `imagebox_<version>_x64-setup.exe` from **Releases** and open it.
2. If Windows says "Windows protected your PC", choose **More info** → **Run anyway**. It appears because the installer has no code-signing certificate yet.
3. You can install over an older version. Your images and boards stay where they are. Back up the library first (see section 9).

## 2. Add images and videos

- Drag files, or images from a web page, onto the board.
- Copy an image or a link and press `Ctrl+V`.
- Press `Ctrl+L` and paste a link to an image, video or post.
- Press **Add file** on the top bar.

The limits are 100 MB for an image and 1 GB for a video. Video files can be MP4, M4V, MOV or WebM. If one doesn't open, convert it to MP4 (H.264).

## 3. Move around the board

| To | Do this |
| --- | --- |
| Move the board | Hold the right button and drag, hold the wheel button and drag, or hold `Space` and drag with the left button |
| Zoom | Turn the mouse wheel |
| Fit everything in the window | `F` |
| Select several items | Drag a box on empty space, or hold `Shift` and click |
| Resize | Drag the corner of the selected item |
| Rotate freely | Drag the rotation dot of the selected item; hold `Shift` for 15° steps |
| Open an item's menu | Right-click |

The top bar is hidden until you point at the top edge of the window. To keep it visible, go to **⚙ Settings → General** and untick **Hide the top bar until the pointer is at the top edge**.

## 4. Videos

- Click a video to show its controls. Click empty space to hide them.
- The controls play, pause, seek, loop, and change the speed and volume.
- Press `K` to play or pause, and `,` or `.` to go back or forward one frame.
- Up to 4 video files play at the same time.
- Press `P` to pop a video or image out to its own window.

YouTube videos are not downloaded. The board keeps only the link and the cover. Playing one connects to YouTube, so you need the internet. Videos whose owner doesn't allow playing outside YouTube can't play on the board, and playlist links aren't supported yet.

## 5. Post links and sign-in

The built-in **Gallery** plugin fetches images and videos from post links on many sites, such as Instagram, Facebook, X, Pinterest, pixiv and Bluesky.

1. Go to **⚙ Settings → Plugins** and press **Enable**.
2. Some posts need an account. Press **Sign in** next to the site and sign in in the window that opens. This is available for Instagram, Facebook, X and pixiv.
3. Tick **Stay signed in** if you don't want to sign in each time the app starts.

Only the first 50 files of a post are imported. A site can change and stop working for a while; try updating imagebox.

## 6. Library

Press `Ctrl+B` to open the library. It keeps every image and video you added, even after you remove it from a board. Drag an item from the library to use it again. Right-click to edit tags, copy the source link, save a copy or delete it from the library. Deleted files go to the Recycle Bin.

## 7. Shortcuts

Change the keys in **⚙ Settings → Shortcuts**: click a key, then press the new one. If another command uses that key, the app asks before moving it. These are the defaults:

| Command | Key |
| --- | --- |
| Show/hide the window (from any program) | `Ctrl+Alt+R` |
| Clean mode | `Tab` |
| Library | `Ctrl+B` |
| Keep on top | `Ctrl+T` |
| Link bar | `Ctrl+L` |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` |
| Fit to window | `F` |
| Arrange | `A` |
| Show sources | `S` |
| Flip | `H` |
| Grayscale | `G` |
| Rotate right / left 90° | `R` / `Shift+R` |
| Bring to front / Send to back | `]` / `[` |
| Pop out to a window | `P` |
| Remove from board | `Delete` |
| Play/pause a video | `K` |
| Back / forward one frame | `,` / `.` |

`Ctrl+V`, `Esc`, `Enter`, holding `Space` to drag, and mouse buttons can't be changed.

## 8. Internet use

The app goes online by itself only to check for updates when it starts. You can turn that off in **⚙ Settings → General**. Downloading from links, using plugins and playing YouTube only happen when you ask for them.

## 9. Back up the library

The library is in `C:\Users\<your name>\imagebox`. If you moved it, **⚙ Settings → Library** shows where it is.

1. Close imagebox.
2. Copy the whole `imagebox` folder somewhere else.

To go back to a backup, close the app and put the copied folder in its place. Don't copy only `refboard.db`: the image files are in the subfolders.
