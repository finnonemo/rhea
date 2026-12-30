# File upload: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android); the iOS glass look of the buttons isn't here. When to use a File upload, and what to write in it, is in its usage page.
> The tables are generated from the design's own values, except the heights of whole rows, blocks and buttons, which were read in the design file.

A File upload asks for a document or a picture from the user's device, shows each file as it goes up, and lets the user remove it or try again.

## Choose List and Size

| Need | Use |
|---|---|
| One or more files for one request | List Item: a row for each file, under the zone |
| Several pictures | List Media: square tiles that wrap, under the zone |
| One picture, shown large | List Single, Medium: the picture takes the zone's place |
| One file in a tight form | List Single, Small: an 80 high zone, then the file's row |

- Small takes one file only.
- A slot for one file hides its zone once the file is in, and shows it again after Remove.
- **An identity or bank document:** use rows with a file icon, not pictures. See [Files are often private](#files-are-often-private).
- One slot asks for one document, and its Title names it. Two documents are two File uploads.

## Anatomy

```
File upload
  Title                  optional: names the document
  Description            optional, under the Title
  Zone (Medium)          a filled area that takes a drop
    Prompt               "Drop the file to upload"
    Helper text          the limits: size, types, how many
    Button               "Upload document", opens the picker
  Small zone (Small)     file icon, Title, one line of Helper text, a + button
  Error line             Medium: an icon and a message
  File list or grid      a row or a tile for each file
    File row             tile, name, second line, Remove, and Retry after a failure
```

While one file uploads in Single Medium, the zone holds a [Progress bar](progress-bar.md) and a Cancel [Button](button.md) instead.

## Color

![A Medium File upload when enabled, under a dragged file, disabled and with an error, in Light and Dark, with the tokens of the zone and its texts](pictures/file-upload-color.png)

**The uploader**

| State | Zone fill | Title | Prompt | Helper text | Button | Small zone fill |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | `--text-secondary` | `--text-primary` | `--text-helper` | Primary, Inverse | `--field` |
| **Drag over** | `--field-hover` | `--text-secondary` | `--text-primary` | `--text-helper` | Primary, Inverse | `--field-hover` |
| **Disabled** | `--field` | `--text-disabled` | `--text-disabled` | `--text-disabled` | Secondary, Default, disabled | `--field` |
| **Error** | `--field` | `--text-secondary` | `--text-primary` | `--text-helper` | Primary, Inverse | no zone: the file's row |

- The Button is a [Button](button.md), Small, with a `plus`. In Small it is an [Icon button](icon-button.md). Take their colours and states from those pages.
- Small zone: title `--text-primary`, helper text `--text-helper`, tile `--layer-02` with `file-arrow-up` in `--icon-secondary`. Disabled, the texts and the icon dim.
- The error line: text `--text-negative`, `circle-exclamation` `--icon-negative`.
- After a pick in Small, the file's row sits in a frame: 2 `--sizing-stroke-selected` of `--border-subtle`.

![A file row in each of its seven states, in Light and Dark, with the tokens of the name and the second line](pictures/file-upload-file-color.png)

**A file row, Standard**

| State | File name | Second line says | Its colour | Icon beside it | Tile fill | Buttons |
| --- | --- | --- | --- | --- | --- | --- |
| **Uploaded** | `--text-primary` | its size | `--text-secondary` | none | `--layer-02` | Remove |
| **Uploading** | `--text-primary` | "Uploading…" and a bar | `--text-secondary` | none | `--layer-02` | Remove |
| **Success** | `--text-primary` | "Upload successful" | `--text-positive` | `circle-check` `--icon-positive` | `--layer-02` | Remove |
| **Focus** | `--text-primary` | its size | `--text-secondary` | none | `--layer-02` | Remove |
| **Error** | `--text-primary` | why it failed | `--text-negative` | `circle-exclamation` `--icon-negative` | `--notification-error-background` | Remove, Retry |
| **Disabled** | `--text-disabled` | its size | `--text-disabled` | none | `--layer-02` | Remove |

- The row's fill is `--layer-01`. While loading (Skeleton) it is `--skeleton-background`.
- The file icon in the tile is 20, in `--icon-secondary`. The status icon is 15 in Standard and 17 in Compact.
- Focus, on the row itself: 2 `--sizing-focus-ring` of `--focus`. It shows only when the row takes focus, not its buttons.
- A failed row's tile has an edge: 2, `--support-error`.
- Disabled, the tile is at 40% opacity.

**A file row, Compact**: one line, with no second line.

| State | File icon | Status before the buttons | Buttons |
| --- | --- | --- | --- |
| **Uploaded** | yes | none | Remove |
| **Uploading** | yes | a spinner | Remove |
| **Success** | yes | `circle-check` `--icon-positive` | Remove |
| **Focus** | yes | none | Remove |
| **Error** | no | `circle-exclamation` `--icon-negative` | Retry |
| **Disabled** | yes | none | Remove |

![A file tile when uploaded, uploading, focused, failed, disabled and loading, in Light and Dark](pictures/file-upload-tiles.png)

**A file tile**

| State | Fill | Edge | Shows |
| --- | --- | --- | --- |
| **Uploaded** | `--layer-02` | none | the picture, a Remove button |
| **Uploading** | `--layer-01` | 3, `--border-subtle` | no picture, a spinner in the button |
| **Focus** | `--layer-02` | 3, `--focus` | the picture and an outline |
| **Error** | `--layer-01` | 3, `--support-error` | a warning icon, a Remove button |
| **Disabled** | `--layer-02` | none | the picture, dimmed |
| **Skeleton** | `--skeleton-element` | none | a grey block |

- The picture fills the tile and is cropped to it.
- Over a picture, Remove sits on a 36 disc in `--layer-01`. Without the disc the button is lost on a photo.
- The error icon sits in a 24 box, 2 in from the top and the right.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Description** | Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Prompt** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Helper text** | Medium, Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Error message** | Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Title and Prompt** | Small | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **File name** | row | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Second line of a file** | row | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Medium and a Small File upload with their heights, padding, gaps and button sizes](pictures/file-upload-size.png)

| Part | Height | Padding | Gap | Radius |
| --- | --- | --- | --- | --- |
| **Uploader** | its parts | 0 | 8 `--spacing-03` | none |
| **Zone**, Medium | its parts | 24 `--spacing-06` top and bottom, 16 `--spacing-05` left and right | 12 `--spacing-04` | 12 `--radius-md` |
| **Zone**, Small | at least 80 | 12 `--spacing-04` | 12 `--spacing-04` | 12 `--radius-md` |
| **Picture**, Single once uploaded | 172 | 0 | none | 12 `--radius-md` |
| **Error line** | at least 24 | 0 | 4 `--spacing-02` | none |

![A failed Standard file row and a Compact one, with their height, padding, gaps, tile and button sizes](pictures/file-upload-file-size.png)

| File | Height | Padding top, bottom | Padding left | Padding right | Gap | Name to second line | Tile | Radius |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Row, Standard** | 80; 84 while uploading | 12 `--spacing-04` | 12 `--spacing-04` | 12 `--spacing-04` | 12 `--spacing-04` | 4 `--spacing-02` | 56 × 56, radius 8 `--radius-sm` | 12 `--radius-md` |
| **Row, Compact** | 48 | 0 `--spacing-00` | 16 `--spacing-05` | 8 `--spacing-03` | 8 `--spacing-03` | no second line | icon only, 24 × 28 | 12 `--radius-md` |
| **Tile** | 80 × 80 | 0 | 0 | 0 | none | no text | the whole tile | 8 `--radius-sm` |

- In px, with the token's name in code where it has one.
- Rows are 8 `--spacing-03` apart, tiles 8 `--spacing-03` both ways. A grid has at most 3 tiles across on a phone.
- The Button looks 36 high and takes a tap in 48. Each button on a file is 48 × 48.
- Heights are minimums: they grow when the user enlarges text.
- While the form loads: Medium shows a 120 × 16 block for the Title and a 136 high block in `--skeleton-element`; Small shows one 80 high block.

## File names

![A long file name in a Standard row and in a Compact row, shortened in the middle so that the end and .pdf stay](pictures/file-upload-names.png)

- A name stays on one line. When it is too long, **cut it in the middle**, never the end, so that the extension always shows.
- On Android use a middle ellipsis, on iOS `.byTruncatingMiddle`. CSS has none: keep the last characters, with the extension, in a part that doesn't shrink, and let the first part end in an ellipsis. Screen readers get the whole name.
- At large text sizes, keep the extension and let the first part get shorter.
- Show the name as text, never as HTML.

## States

![File uploads with a file uploading and uploaded, in List Item, Single and Small, a failed, a disabled and two loading ones, in Light and Dark](pictures/file-upload-states.png)

### The uploader on the web

| State | How |
|---|---|
| Disabled | `disabled` on the input, and on each file's buttons |
| Error | `aria-invalid="true"` on the input, and the message in `aria-describedby` |
| Skeleton | `aria-busy="true"` on the block, with no input |

### A file, from pick to gone

| State | The user sees | The user can | On the web |
|---|---|---|---|
| Uploading | "Uploading…" and a bar | cancel, with Remove (Cancel in Single Medium) | a [Progress bar](progress-bar.md) with a real value |
| Uploaded | the size | remove | |
| Success | a green check, "Upload successful" | remove | |
| Failed | a red icon and edge, why it failed | try again, or remove | |
| Removed | the row leaves the list | | remove the item |

- Use Success for a file the user has just sent, and Uploaded for one the form already holds. **Open question 1**
- Show Retry only when trying again can work, such as after a lost connection. For a wrong type or size, show Remove only. The design shows Retry on every failed row. **Open question 2**
- A Compact row that failed has no reason and no Remove. This draft keeps Remove beside Retry, and writes the reason under the list. **Open question 3**
- A tile that failed has no reason and no Retry, and the button of an uploading tile shows a spinner. This draft names the file and the reason under the grid, and lets the spinner button cancel. **Open question 4**

## Choosing files

- Use one real `<input type="file">`. Hide it from sight, but not with `display: none`, so that it keeps the focus. Draw the Button as its `<label>`, and show the focus ring on the label.
- There is **one Tab stop**. The zone is not one: the input is the keyboard way in. A tap or click anywhere on the zone may open the picker too.
- **Say the limits before the pick:** the size first, then the types, and for several files, how many. Small shows only one line of them, so write the rest where it can be read before the tap. **Open question 5**
- Set `accept`, and `multiple` for Item and Media. Both only guide the picker. Check type, size and count in your code, and again on the server.
- Clear the input's value after each pick, so that the same file can be picked again.
- **Phones:** the system picker offers the camera, the photo library and files. Don't set `capture` unless the picture must be taken now, because it can skip the library. In an app, offer "ถ่ายรูป", "เลือกจากคลังภาพ" and "เลือกไฟล์" in an action sheet or a bottom sheet. When the camera isn't allowed, keep the other two.
- A phone's camera can give a type you don't list, such as HEIC. Accept it, or convert it, or say so in the Helper text.
- A required slot left empty: Medium shows the error line. Small has no look for it: this draft shows the same line under the zone. **Open question 6**

### Drag and drop

- Only where a drop is possible: the web and iPad. The design shows the Prompt on every screen; this draft leaves it out on a phone. **Open question 7**
- While a file is over the zone, its fill changes to `--field-hover`. In Small, the Prompt takes the Title's place. A drop starts the upload.
- A dropped file goes through the same checks as a picked one. A drop can bring several files, so a one-file slot takes none of them and says why.
- Stop the browser from opening a file dropped beside the zone.
- On Medium only the fill shows the drag, and Single Medium has no drag look. **Open question 8**

## Behaviour

- The upload starts as soon as the file is picked. **Cancel** stops the request, and the file leaves the list.
- **Retry** sends the same file again. Keep it in memory until it is uploaded or removed.
- An error about **one file** goes on its row. An error about **the whole slot** (required, too many) goes on the error line.
- Motion, as duration and curve. With reduced motion, only fades stay.

| Change | Motion |
|---|---|
| Drag over starts or ends | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` |
| A file arrives in the list | 150 ms, `cubic-bezier(0, 0, 0.38, 0.9)` |
| A file is removed | 110 ms, `cubic-bezier(0.2, 0, 1, 0.9)` |
| Uploading ends; the zone hides or returns | 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` |

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Control | `<input type="file">` | a button | a button |
| Name | the Button's words and the Title | the same | the same |
| Limits | `aria-describedby`: Description and Helper text | hint | read after the name |
| Slot error | `aria-invalid="true"`, the message in `aria-describedby` | value, and announced | state, and announced |
| Files | `<ul>`, each file an `<li>` | a list | a list |
| Tile picture | `alt` is the file name | label | content description |
| Row icon or picture | hidden | hidden | hidden |

- **Names of the buttons** say the file: "ลบ report.pdf", "ยกเลิกการอัปโหลด report.pdf" while it uploads, "ลองอัปโหลดอีกครั้ง report.pdf".
- **Announce** in one polite live region (`role="status"`) that is on the page from the start: the upload started, finished, failed with the reason, or the file was removed. Don't announce every percent.
- The progress bar is named with the file.

### Focus

| After | Focus goes to |
|---|---|
| A pick, when the Button stays | the Button |
| A pick or a drop, when the Button leaves | the file's first button |
| Retry | the file's Remove |
| Remove | the next file's first button, else the previous file's, else the upload Button |
| Cancel in Single Medium | the upload Button |

- Tab follows the screen: the upload Button, then each file's buttons from the top, Remove before Retry.

## Files are often private

Treat every picked file as private: it is often an identity or bank document.

- Don't show its contents where it isn't needed. For documents, show a file icon and the name, not a preview. A Single Medium upload always shows the picture once done: don't use it for documents. **Open question 9**
- Don't write its contents or its name to logs, error reports or analytics.
- Don't put its name in a page address or a query string.
- Free any preview you make (`URL.revokeObjectURL`) when the file is removed or the screen closes.
- Send it over an encrypted connection.
- **The server checks the type and the size again**, from the file itself and not only its name. Your checks on the screen only help the user.

## Example

One way to write it, not the only one.

```html
<div class="file-upload">
  <p id="doc-title">เอกสารประกอบ</p>
  <div class="zone">
    <p id="doc-hint">สูงสุด 3 ไฟล์ ไฟล์ละไม่เกิน 5 MB (.jpg, .png, .pdf)</p>
    <input class="visually-hidden" type="file" id="doc" accept=".jpg,.jpeg,.png,.pdf"
           multiple aria-labelledby="doc-button doc-title" aria-describedby="doc-hint">
    <label for="doc" class="button" id="doc-button">อัปโหลดเอกสาร</label>
  </div>
  <ul role="list">
    <li>
      <span>report.pdf</span> <span>1.2 MB</span>
      <button type="button" aria-label="ลบ report.pdf">🗑</button>
    </li>
  </ul>
  <p role="status" class="visually-hidden"></p>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] With only a keyboard, you can pick, remove, cancel and retry, and the focus is never lost.
- [ ] The limits are read with the Button, before the picker opens.
- [ ] A file of the wrong type or size is refused when picked and when dropped, and the server refuses it too.
- [ ] A screen reader says when a file is done, failed or removed, and each Remove names its file.
- [ ] A very long name still shows its extension, also with text at 200%.
- [ ] The same file can be picked again after you remove it.
- [ ] On a phone, the user can take a photo or pick one they have.
- [ ] No file name or content is in your logs, addresses or analytics.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-02` | `Layer/layer-02` | Navy/5 `#f2f3f4` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--notification-error-background` | `Notification/notification-error-background` | Red/5 `#fff5f5` | Red/15A `#f7323226` | Red/15A `#f7323226` | Red/15A `#f7323226` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Success or Uploaded.** The design has both and doesn't say when to use each.
2. **Retry that can't work.** The design shows Retry on every failed row. This draft hides it for a wrong type or size.
3. **A failed Compact row** has only an icon and Retry. This draft adds Remove, and the reason under the list.
4. **A failed or uploading tile** has no reason, no Retry and maybe no way to cancel. This draft writes them under the grid.
5. **Small's limits.** Only the first line of the Helper text shows, which can hide the accepted types.
6. **Small, required and empty.** There is no look. This draft uses Medium's error line.
7. **The Prompt on a phone.** The usage page keeps drag and drop to the web and iPad, but the design shows the Prompt everywhere.
8. **The drag look.** A change of fill is faint, and Single Medium has none. A dashed edge or a new Prompt would show it better.
9. **Single Medium and documents.** It has no look with a file icon once uploaded.
