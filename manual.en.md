[ภาษาไทย](manual.th.md)

# imagebox user manual

For imagebox 0.2.2 on Windows. imagebox is a free floating board on your desktop for reference images, links and videos.

## 1. Install

1. Download `imagebox_<version>_x64-setup.exe` from **Releases** and open it.
2. If Windows says "Windows protected your PC", choose **More info** → **Run anyway**. It appears because the installer has no code-signing certificate yet.
3. You can install over an older version. Your images and boards stay where they are. Back up the library first (see section 9).

**If Smart App Control blocks the installer:** Smart App Control is a Windows 11 protection that blocks apps that have no code-signing certificate and that Windows does not know yet. There is no **Run anyway** button in this case, and imagebox cannot be installed on that PC for now. To see whether it is on, open **Windows Security** → **App & browser control** → **Smart App Control**. We do not recommend turning it off to install imagebox, because it protects the whole PC.

**Updates:** when a newer version is out, a window shows what is new and lets you choose **Update now**, **Later** or **Skip this version**. **Update now** saves the board, downloads and installs the update, then opens the app again. If it comes out while you are working, only a dot appears in the top bar: press it to open the window. To check yourself, use **Settings → About → Check for updates**.

## 2. Add images and videos

- Drag files, or images from a web page, onto the board.
- Copy an image or a link and press `Ctrl+V`.
- Right-click and choose **Paste link…**, or press `Ctrl+L`. A field opens at the pointer: paste a link to an image, video or post and press `Enter`.
- Right-click the board and choose **Add file…**.

The limits are 100 MB for an image and 1 GB for a video. Video files can be MP4, M4V, MOV or WebM. If one doesn't open, convert it to MP4 (H.264).

## 3. Move around the board

| To | Do this |
| --- | --- |
| Move the board | Hold the right button and drag, hold the wheel button and drag, or hold `Space` and drag with the left button |
| Zoom | Turn the mouse wheel |
| Fit everything in the window | `F` |
| Select several items | Drag a box on empty space, or hold `Shift` and click |
| Resize | Drag the corner of the selected item |
| Rotate freely | Drag the rotation dot of the selected item; hold `Shift` for 15° steps. Images only, not videos |
| Open the menu | Right-click empty space, or an item for its own commands |

Every command is in the right-click menu: adding files and links, undo, boards, view, window, settings and closing the app.

The top bar has the board name, the background opacity slider, the pin to keep the window on top, and the buttons to minimize, maximize and close. Drag it to move the window. It is hidden until you point at the top edge of the window. To keep it visible, go to **Settings → General** and turn off **Hide the top bar until the pointer is at the top edge**.

### Folders on the board

Use folders to keep references for each subject apart and the board uncluttered. You can arrange things inside a folder just as on the main board, and put folders inside folders.

- **Create:** right-click empty space and choose **New folder**, or select several items, right-click and choose **Put in new folder**.
- **Put in:** drop items on the folder, from the board, the library, your files or a web page.
- **Open:** double-click the folder. Anything you paste or add while inside goes into it.
- **Go back:** click a name in the path at the top left.
- **Take out:** while you drag, a folder icon shows at the bottom centre. Drop an item on it to move it up one level. You can also drop it on a name in the path, or right-click it and choose **Move out of folder**.
- **Rename:** right-click the folder and choose **Rename**.
- **Move to the library:** drag the folder onto **All** or a folder in the library panel, or right-click it and choose **Move to library…**. The library gets a folder of the same name with the images and subfolders in it. If one is there already, they are added to it. The folder leaves the board.
- **Bring from the library:** drag a folder from the library panel onto the board, or right-click it there and choose **Put on the board**. The board gets the folder with everything in it, and the library keeps its own.
- **Remove:** right-click the folder and choose **Remove folder**. Nothing is lost: its contents come back up to where the folder was.

`Ctrl+Z` undoes all of these on the board. After a move to the library it brings the folder back to the board, and the one in the library stays. Otherwise folders on the board are separate from folders in the library: changing one doesn't change the other.

## 4. Videos

- Click a video to show its controls. Click empty space to hide them.
- The controls play, pause, seek, loop, and change the speed and volume.
- Press `K` to play or pause, and `,` or `.` to go back or forward one frame.
- Up to 4 video files play at the same time.
- Press `P` to pop a video or image out to its own window.
- In that window, turn the mouse wheel to zoom in where you point. Hold the right button or the wheel button and drag to look around. YouTube videos can't be zoomed.
- Drag any edge or corner of that window to give the frame any size and shape. The picture always fills it, and the frame hides what doesn't fit. Double-click the picture to fit the frame to it and see it whole.
- Drag anywhere on the picture or video to move that window. To press something inside the YouTube player, such as Skip ad, double-click the video first.

YouTube videos are not downloaded. The board keeps only the link and the cover. Playing one connects to YouTube, so you need the internet. Videos whose owner doesn't allow playing outside YouTube can't play on the board, and playlist links aren't supported yet.

YouTube doesn't allow anything to cover its player, so a video you opened stays in front of the whole board. If you bring another item to the front of it, or send the video to the back, it returns to its cover and remembers where you stopped.

## 5. Post links and sign-in

The built-in **Gallery** plugin fetches images and videos from post links on many sites, such as Instagram, Facebook, X, Pinterest, pixiv and Bluesky.

1. Go to **Settings → Plugins** and press **Enable**. If you already pasted a link and its card on the board says the plugin is off, press **Enable plugin** on the card and confirm. The link is fetched at once, along with other cards waiting for the same plugin.
2. Some posts need an account. Press **Sign in** next to the site and sign in in the window that opens. This is available for Instagram, Facebook, X and pixiv.
3. Tick **Stay signed in** if you don't want to sign in each time the app starts.

Only the first 50 files of a post are imported. A site can change and stop working for a while; try updating imagebox.

## 6. Library

Press the arrow tab on the right edge of the board, or `Ctrl+B`, to open the library. Press it again to fold the library away. It keeps every image and video you added, even after you remove it from a board. Drag an item from the library to use it again. Right-click to edit tags, copy the source link, save a copy or delete it from the library. Deleted files go to the Recycle Bin.

Drag the left edge of the library to make it wider or narrower. Double-click the edge to go back to the normal width.

Drag an image or video onto another one in the library and the two change places. While you drag, the other image already moves over, and a dashed frame shows where yours will land. **All** and the folders share this order. New images go on top, and `Ctrl+Z` does not undo a change of order.

To select several, press the mouse button on an empty spot beside the images and drag a frame over them, or hold `Ctrl` or `Shift` and click. Then drag any one of them and they all go in where you drop them. Hold `Ctrl` or `Shift` while drawing the frame to add to the selection.

Press `Delete` to delete every selected item from the library. The app asks first and names the boards that use them. Deleting also takes them off those boards, and `Ctrl+Z` can't bring them back.

Use folders to sort your images and videos.

- **Create:** press **New folder**, or right-click a folder and choose **New subfolder**. Type a name and press `Enter`.
- **Move images:** drag them onto a folder, or right-click and choose **Move to folder…**. To take them out of a folder, move them to **Unsorted**.
- **Move a folder:** drag it onto another folder, or onto **All** to bring it back to the top level.
- **Rename:** right-click a folder and choose **Rename**.
- **View:** click a folder to see what is in it, including everything in its subfolders.
- **Hide the list:** press **Folders** above the list, and press it again to show it. imagebox remembers your choice.
- **Delete:** right-click a folder and choose **Delete folder**. Images and videos are not deleted. Everything inside moves up one level; from a top-level folder, images go to **Unsorted**.

An image can be in only one folder. To put it in several groups, use tags. Folders exist only inside imagebox and don't appear in File Explorer. They are not the same as folders on the board (see section 3). `Ctrl+Z` does not undo folder changes.

## 7. Shortcuts

Change the keys in **Settings → Shortcuts**: click a key, then press the new one. If another command uses that key, the app asks before moving it. These are the defaults:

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
| Remove from board / delete what is selected in the library | `Delete` |
| Play/pause a video | `K` |
| Back / forward one frame | `,` / `.` |

`Ctrl+V`, `Esc`, `Enter`, holding `Space` to drag, and mouse buttons can't be changed.

## 8. Internet use

The app goes online by itself only to check for updates, when it starts and every 6 hours while it runs. You can turn that off in **Settings → General**. Downloading from links, using plugins and playing YouTube only happen when you ask for them.

## 9. Back up the library

The library is in `C:\Users\<your name>\imagebox`. If you moved it, **Settings → Library** shows where it is.

1. Close imagebox.
2. Copy the whole `imagebox` folder somewhere else.

To go back to a backup, close the app and put the copied folder in its place. Don't copy only `refboard.db`: the image files are in the subfolders.
