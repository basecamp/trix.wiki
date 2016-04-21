    src/
    └── trix
        ├── BANNER.erb
        ├── VERSION
        ├── config
        │   ├── block_attributes.coffee
        │   ├── css.coffee
        │   ├── file_size_formatting.coffee
        │   ├── index.coffee
        │   ├── lang.coffee
        │   ├── selection_elements.coffee
        │   ├── serialization.coffee
        │   ├── text_attributes.coffee
        │   ├── toolbar.coffee
        │   └── undo_interval.coffee
        ├── controllers
        │   ├── attachment_editor_controller.coffee
        │   ├── composition_controller.coffee
        │   ├── controller.coffee
        │   ├── editor_controller.coffee
        │   ├── input_controller.coffee
        │   └── toolbar_controller.coffee
        ├── core
        │   ├── basic_object.coffee
        │   ├── collections
        │   │   ├── element_store.coffee
        │   │   ├── hash.coffee
        │   │   ├── index.coffee
        │   │   ├── object_group.coffee
        │   │   └── object_map.coffee
        │   ├── helpers
        │   │   ├── collections.coffee
        │   │   ├── custom_elements.coffee
        │   │   ├── dom.coffee
        │   │   ├── extend.coffee
        │   │   ├── functions.coffee
        │   │   ├── global.coffee
        │   │   ├── index.coffee
        │   │   ├── objects.coffee
        │   │   ├── ranges.coffee
        │   │   ├── selection.coffee
        │   │   └── strings.coffee
        │   ├── index.coffee
        │   ├── object.coffee
        │   └── utilities
        │       ├── index.coffee
        │       ├── operation.coffee
        │       └── utf16_string.coffee
        ├── elements
        │   ├── trix_editor_element.coffee
        │   └── trix_toolbar_element.coffee
        ├── index.coffee.erb
        ├── inspector
        │   ├── debugger.coffee
        │   ├── element.coffee
        │   ├── index.coffee
        │   ├── templates
        │   │   ├── debug.jst.eco
        │   │   ├── document.jst.eco
        │   │   ├── performance.jst.eco
        │   │   ├── render.jst.eco
        │   │   ├── selection.jst.eco
        │   │   └── undo.jst.eco
        │   ├── view.coffee
        │   ├── views
        │   │   ├── debug_view.coffee
        │   │   ├── document_view.coffee
        │   │   ├── performance_view.coffee
        │   │   ├── render_view.coffee
        │   │   ├── selection_view.coffee
        │   │   └── undo_view.coffee
        │   └── watchdog
        │       ├── deserializer.coffee
        │       ├── index.coffee
        │       ├── player.coffee
        │       ├── player_controller.coffee
        │       ├── player_element.coffee
        │       ├── player_view.coffee
        │       ├── recorder.coffee
        │       ├── recording.coffee
        │       └── serializer.coffee
        ├── models
        │   ├── attachment.coffee
        │   ├── attachment_manager.coffee
        │   ├── attachment_piece.coffee
        │   ├── block.coffee
        │   ├── composition.coffee
        │   ├── document.coffee
        │   ├── editor.coffee
        │   ├── html_parser.coffee
        │   ├── location_mapper.coffee
        │   ├── managed_attachment.coffee
        │   ├── piece.coffee
        │   ├── point_mapper.coffee
        │   ├── selection_manager.coffee
        │   ├── splittable_list.coffee
        │   ├── string_piece.coffee
        │   ├── text.coffee
        │   └── undo_manager.coffee
        ├── observers
        │   ├── mutation_observer.coffee
        │   └── selection_change_observer.coffee
        ├── operations
        │   ├── file_verification_operation.coffee
        │   └── image_preload_operation.coffee
        └── views
            ├── attachment_view.coffee
            ├── block_view.coffee
            ├── document_view.coffee
            ├── object_group_view.coffee
            ├── object_view.coffee
            ├── piece_view.coffee
            ├── previewable_attachment_view.coffee
            └── text_view.coffee

# Views

`Trix.ObjectView`
* `@childViews` - nested object views to display the parts of a block. For example, the TextView contains a list of Pieces that represent the characters of the string.

* `#createNodes` - creates the HTML nodes that represent the block

Subclasses:
   * `Trix.PieceView`
   * `Trix.DocumentView`
   * `Trix.ObjectGroupView`
   * `Trix.TextView`
   * `Trix.BlockView`
   * `Trix.AttachmentView`
       * `Trix.PreviewableAttachmentView`
