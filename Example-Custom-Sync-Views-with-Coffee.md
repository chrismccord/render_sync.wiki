This improvement for [Custom Sync Views and javascript hooks](https://github.com/chrismccord/render_sync#custom-sync-views-and-javascript-hooks)

``` coffee
class RenderSync.TodoListRow extends RenderSync.View
  beforeInsert: ($el) ->
    $el.hide()
    @insert($el)

  afterInsert: ->
    @$el.fadeIn 'slow'

  afterUpdate: ($el) ->
    @$el.fadeOut 'slow', ->
      $(this).html($el).fadeIn 'slow'

  beforeRemove: ->
    @$el.fadeOut 'slow', => @remove()
```