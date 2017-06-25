# DraggableDirective

## Interface
* Inputs
    * options: DraggableOptions;
    * dragModel: any;
    * parent: any;
* Outputs
    * onDragStart:  EventEmitter<Draggable>;
    * onDragEnd:  EventEmitter<Draggable>;
* Properties
    * nativeElement: HTMLElement;
* Methods
    * startDrag: (event: DragEvent) => void;
    * endDrag: () => void;

## Inputs
### options
Options let you customize the basic functionality of a *draggable*
* Example
```html
<div frenetiq-draggable [options]="myOptions"></div>
```
```js
//Inside the component...
myOptions = {
    isDisabled: true //Disable this draggable for now
}
```
* Interface 
    * `isDisabled: boolean` Used to disable dragging on a draggable item.
    * `containerTags?: {[key: string]: boolean}` Used to describe which containers are valid drop targets
        * A _Draggable_ can have multiple enabled _tags_
        * Multiple _Containers_ can have the same _tag_ and one _Container_ may also have multiple _tags_
         ```js
         //Enable dropping into "container1" but disable dropping into "container2"
         {
            containerTags: {"container1": true, "container2": false}
         }
         ```
### dragModel
DragModel lets you pass data via the drag events.

```html
<div frenetiq-draggable [dragModel]="'Hello world!'"></div>
```
```js
dragService
    .onDragStart()
    .subscribe(draggable => {
        console.log(draggable.model);
    });
```
### parent
Parent is a special kind of data. _ContainerDirectives_ will check on drop if they are the _parent_ and behave accordingly.
```html
<div #myContainer="frenetiq-container" (onChildDrop)="/*Do something when a child is dropped*/">
    <p frenetiq-draggable [parent]="myContainer">Child 1</p>
    <p frenetiq-draggable [parent]="myContainer">Child 2</p>
</div>
```
## Output
### onDragStart
An event fired when the __element__ starts being dragged.
```html
<div frenetiq-draggable (onDragStart)="handleDragStart($event)">...</div>
```
### onDragEnd
An event fired when the __element__ is released
```html
<div frenetiq-draggable (onDragEnd)="handleDragEnd($event)">...</div>
```