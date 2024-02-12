### Introduction
Angular is a web framework that empowers developers to build fast, reliable applications.
Maintained by a dedicated team at Google, Angular provides a broad suite of tools, APIs, and libraries to simplify and streamline your development workflow. Angular gives you a solid platform on which to build fast, reliable applications that scale with both the size of your team and the size of your codebase.

Link: https://angular.dev/overview

### Start project

Install angular cli
```
npm i -g @angular/cli
```

Version angular
```
ng version
```

Start a new project
```
ng new [name project]
```

### Struct files
![struct files Angular](https://github.com/RychardGutierrez/angular-course/assets/59939891/7809db77-b5ed-4054-9e97-564e8d5b3666)

### Pass properties to template

```
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css',
})
export class AppComponent {
  city = 'New York';
}
```
In the html document
```
<h3>{{ city }}</h3>

```


