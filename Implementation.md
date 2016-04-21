_This is a work in progress and will evolve as I (@jeffreyguenther) spelunk the code base. If others want to join in the effort, you are most welcome._

# Keyboard Shortcuts
* <kbd>backspace</kbd> - deletes backward
* <kbd>delete</kbd> - deletes forward
* <kbd>return</kbd> - insert line break
* <kbd>tab</kbd> - increase indent level if inside a list
* <kbd>left</kbd> - move cursor one character to left
* <kbd>right</kbd> - move cursor one character to right
* <kbd>control</kbd> - <kbd>d</kbd> - deletes forward
* <kbd>control</kbd> - <kbd>h</kbd> - deletes backward
* <kbd>control</kbd> - <kbd>0</kbd> - inserts line break

# Event Handling

Events flow from `InputController` to `EditorController`.

# Views

`Trix.ObjectView`
Provides base rendering methods

Subclasses:

Each of the subclasses is responsible for creating the `HTMLElement`s needed to display the block.

   * `Trix.PieceView`
   * `Trix.DocumentView`
   * `Trix.ObjectGroupView`
   * `Trix.TextView`
   * `Trix.BlockView`
   * `Trix.AttachmentView`
       * `Trix.PreviewableAttachmentView`