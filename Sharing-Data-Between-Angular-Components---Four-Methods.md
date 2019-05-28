1.  Parent to Child :  @Input() decorator to allow data to be passed via the template.

parent.component.ts

`import { Component } from '@angular/core';

@Component({
  selector: 'app-parent',
  template: `
    <app-child [childMessage]="parentMessage"></app-child>
  `,
  styleUrls: ['./parent.component.css']
})
export class ParentComponent{
  parentMessage = "message from parent"
  constructor() { }
}
`

child.component.ts

`import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-child',
  template: `
      Say {{ message }}
  `,
  styleUrls: ['./child.component.css']
})
export class ChildComponent {

  @Input() childMessage: string;

  constructor() { }

}
`

2. Child to Parent : @ViewChild (ComaponentName) allows a one component to be injected into another, giving the parent access to its attributes and functions.

parent.component.ts

`import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { ChildComponent } from "../child/child.component";

@Component({
  selector: 'app-parent',
  template: `
    Message: {{ message }}
    <app-child></app-child>
  `,
  styleUrls: ['./parent.component.css']
})
export class ParentComponent implements AfterViewInit {

  @ViewChild(ChildComponent) child;

  constructor() { }

  message:string;

  ngAfterViewInit() {
    this.message = this.child.message
  }
}`

child.component.ts

`import { Component} from '@angular/core';

@Component({
  selector: 'app-child',
  template: `
  `,
  styleUrls: ['./child.component.css']
})
export class ChildComponent {

  message = 'Hola Mundo!';

  constructor() { }

}`

3. Child to Parent: @Output() and EventEmitter.

parent.component.ts
`import { Component } from '@angular/core';`

`@Component({`
  `selector: 'app-parent',`
  `template: ``
    `Message: {{message}}`
    `<app-child (messageEvent)="receiveMessage($event)"></app-child>`
  ``,`
  `styleUrls: ['./parent.component.css']`
`})`
`export class ParentComponent {`

  `constructor() { }`

  `message:string;`

  `receiveMessage($event) {`
    `this.message = $event`
  `}`
`}`
