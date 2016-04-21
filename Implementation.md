_This is a work in progress and will evolve as I (@jeffreyguenther) spelunk the code base. If others want to join in the effort, you are most welcome._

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
