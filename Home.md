**Welcome to my Angular-5 wiki!**

* It's a framework to build client side applications;
* Great for Single Pages Applications;
* Re-usable code;
* Development quicker and easier;
* Unit testing;
* Product from Google using Microsoft Typescript;

**Angular Versions:**
* 2010: Angular JS
* 2016: Angular 2
* Versions 3 was skipped;
* 2016/dec: Angular 4;
* 2017/nov: Angular 5;
* 2018/apr (expected): Angular 6;
* 2018/oct (expected): Angular 7;

**Semanthic Versioning**
- Version 1.2.3
- Major, minor, Fix(patch)

**Building Blocks**
* Modules: features that can be split. For example, we can have a module to a normal user and a module to an admin user;
* Components: Controls a portions of the view on the browser (There is a root component or app component);
* Services: Classes that contains the business logic of our application;

**Building Blocks Summary**
* Angular app: one or more modules;
* Module: one or more components and services;
* Components: HTML and class;
* Services: Business logic;

**Important Files**
- package.json: Contains the dependencies that keeps our libraries working;
- node-modules folder: Place where the packages are installed;

**src Folder** 
- main.ts: main file;
- app/app.modules.ts: root module of your application;
- app/app.components.ts: root component;

**Placing Modules**
- On main.ts, we can see AppModules is being called;
- On the app.module.ts, we can see that is calling our .html, and our .ts files;

main.ts >> app.module.ts >> app.components.ts

**Components**
- html = html;
- class = typescript;
- metadata = information angular needs to decide if it's a component or a regular class;

**To create a Component**:
"ng g c componentName"

**What happens when we create a Component**
- New folder is created inside app folder;
- We can delete the test.component.spec.ts;
- app.module.ts is modified = imported new component, declarations refreshed;
- Now we have to call the tag that is defined on the new component to the main html view;

**Component Selector**
```
- selector: 'app-test' = <app-test></app-test>
- selector: '.app-test' = <div class="app-test"></div>
- selector: '[app-test]' = <div app-test></div>
```

**Component Template**
```
- templateUrl: '/path/index.html'
- template = '<div class="app-test"></div>'
```

**Component Template**
```
- stylesUrl: ['/path/index.html']
- styles = ['div {color: red}']
```

**Interpolation (Things you can do)**
```
<h2>Welcome {{name}}</h2>
<h2>{{2+2}}</h2>
<h2>{{"Welcome "+ name}}</h2>
<h2>{{name.length}}</h2>
<h2>{{name.toUpperCase()}}</h2>
<h2>{{greetUser()}}</h2>
<h2>{{siteUrl}}</h2>
```

**Interpolation (Things you cannot do)**
```
<h2>{{a = 2 + 2}}</h2>
<h2>{{window.location.href}}</h2>
```

**Attribute Binding vs. Property Binding**
- Attributes = HTML (can't change);
- Properties = DOM (can change) = id, classes, etc;

**Property Binding (Why using it? Interpolations have limitations)**
```
<input [id]="myId" type="text" value="Ronaldo">
<input [disabled]="false" [id]="myId" type="text" value="Ronaldo">
<input [disabled]="isDisabled" [id]="myId" type="text" value="Ronaldo">
<input bind-disabled="isDisabled" [id]="myId" type="text" value="Ronaldo">
```

**Class Binding**
```
<h2 class="text-success">Codevolution</h2>
<h2 [class]=successClass>Codevolution</h2>
<h2 class="text-special" [class]=successClass>Codevolution</h2> (Normal class turns dumb)
<h2 [class.text-danger]=hasError>Codevolution</h2>
<h2 [ngClass]="messageClasses">Codevolution</h2> (Verifies all test from variable messageClasses)

public messageClasses = {
  "text-success": !this.hasError,
  "text-danger": !this.hasError,
  "text-special": this.isSpecial
};
```

**Style Bindings**
```
<h2 [style.color]="'orange'">Style Bindings</h2>
<h2 [style.color]="hasError ? 'red' : 'green'">Style Bindings</h2>
<h2 [style.color]="highLightColor">Style Bindings</h2>
<h2 [ngStyle]="titleStyles">Style Bindings</h2>
```

**Event Binding**
```
<button (click)="onClick()">Greet</button>
<button (click)="onClickEvent($event)">Greet</button>  
<button (click)="greeting='Welcome João'">Greet</button> 
```

**Template Variable References (Reffers to a HTML node and it's DOM)**
```
<input #myInput type="text">
<button (click)="logMessage(myInput.value)">Log</button>
```
**Two Way Binding**
```
<input [(ngModel)]="wayName" type="text">
{{wayName}}
```

**Structural Directives**
(They add or remove HTML elements)
- ngIf
- ngSwitch
- ngFor

**ngIf**
```
<div *ngIf="displayName; then thenBlock; else elseBlock"></div>
   <ng-template #thenBlock>
      <h2>Codevolution</h2>
   </ng-template>

   <ng-template #elseBlock>
      <h2>Name is hidden</h2>
   </ng-template>
```

**ngSwitch**
```
<div [ngSwitch]="color">
   <div *ngSwitchCase="'red'">You picked the red color</div>
   <div *ngSwitchCase="'blue'">You picked the blue color</div>
   <div *ngSwitchCase="'green'">You picked the green color</div>
   <div *ngSwitchDefault>Pick again</div>
</div>
```

**ngFor**
```
   <h2>Normal</h2>
   <div *ngFor="let uniqueColor of colors; index as i">
      <p [ngStyle]="{'color': uniqueColor}">{{i}} - {{color}}</p>
   </div>

   <h2>First</h2>
   <div *ngFor="let uniqueColor of colors; first as f">
      <p>{{f}} - {{uniqueColor}}</p>
   </div>

   <h2>Last</h2>
   <div *ngFor="let uniqueColor of colors; last as l">
      <p>{{l}} - {{uniqueColor}}</p>
   </div>

   <h2>Odd - ímpar</h2>
   <div *ngFor="let uniqueColor of colors; odd as o">
      <p>{{o}} - {{uniqueColor}}</p>
   </div>

   <h2>Odd - par</h2>
   <div *ngFor="let uniqueColor of colors; even as e">
      <p>{{e}} - {{uniqueColor}}</p>
   </div>
```

**Component Interaction**
- @Input()
- @Output()

**Sending Data from Parent to Child Component**
```
**Parent HTML**
<app-testing [parentData]="appName"></app-testing>

**Parent JavaScript**
public appName = "João";

**Child HTML**
<h2>{{"Hello " + parentData}}</h2>
<!--h2>{{"Hello " + name}}</h2-->

**Child JavaScript**
@Input() public parentData;
//@Input('parentData') public name;
```


**Sending Data from Child to Parent Component**
```
**Parent HTML**
{{message}}
 <app-testing (childEvent)="message=$event"></app-testing>

**Parent JavaScript**
public message = "";

**Child HTML**
<button (click)="fireEvent()">Send Data</button>

**Child JavaScript**
@Output() public childEvent = new EventEmitter();

//Event created to emit
fireEvent(){
   this.childEvent.emit("Hey Codevolution");  
}
```

**Pipe Examples for Views**
```
<h2>{{name}}</h2>
<h2>{{name | lowercase}}</h2>
<h2>{{name | uppercase}}</h2>
<h2>{{message | titlecase}}</h2>
    
<!-- Shows string after third letter -->
<h2>{{name | slice:3}}</h2>

<!-- Slice with limit -->
<h2>{{name | slice:3:5}}</h2>

<h2>{{person | json}}</h2>

<!-- Minimum Digit, Minimum Decimal, Maximum Decimal -->
<h2>{{5.678 | number:'1.2-3'}}</h2>
<h2>{{5.678 | number:'3.4-5'}}</h2>
<h2>{{5.678 | number:'3.1-2'}}</h2>

<h2>{{0.25 | percent}}</h2>
   
<h2>{{0.25 | currency}}</h2>
<h2>{{0.25 | currency: 'GBP'}}</h2>

<h2>{{date | date:'short'}}</h2>
<h2>{{date | date:'shortDate'}}</h2>
<h2>{{date | date:'shortTime'}}</h2>

<h2>{{date | date:'mediumTime'}}</h2>
<h2>{{date | date:'longTime'}}</h2>
```

**Services**
- We don't need to duplicate the same information to show in different views;
- We can create a service to use it as a source;
- We violate the principles of repeating ourselves;
- We violate the Single Responsibility Principle;

- The solution is a Service (that is a class with a specific purpose);

**Services Advantages**
- Share data;
- Implement application logic;
- External interaction;

**How we use services? R: Dependency injection**

**Dependency Injection**
- Code without DI 
- (We don't have control of our code);
- (anytime that the dependency changes, the car needs to be changed too. A new parameter for example);
```
class Engine{
   constructor();
}
```

```
class Tires{
   constructor();
}
```

```
class Car{
   engine;
   tires;
   constructor(){
      this.engine = new Engine();
      this.tires = new Tires();
   }
}
```

**DI as a design pattern**
- A class receives its dependencies from external resources rather than creating them itself;

**Dependency Injection**
- Code with DI 
```
class Car{
   engine;
   tires;
   constructor(engine, tires){
      this.engine = engine;
      this.tires = tires;
   }
}
```

```
var myEngine = new Engine();
var myTires = new Tires();
var myCar = new Car(myEngine, myTires);
```

```
var myEngine = new Engine();
var myTires = new Tires(parameter);
var myCar = new Car(myEngine, myTires);
```

```
var myEngine = new Engine(parameter);
var myTires = new Tires();
var myCar = new Car(myEngine, myTires);
```

```
var myEngine = new Engine();
var myTires = new Tires();
var depA = new dependency();
var depB = new dependency();
var depAB = new dependency();
var depC = new dependency(depAB);
var myCar = new Car(myEngine, myTires, depA, depB, depAB, depC);
```

**How to Use Services**
- Create the service;
- Register with Injector;
- Declare the service as a dependency in the class that needs it;
- (Employee Service -> Employee List, Employee Detail)

**1- Creating Service**
ng g s nameoftheservice

```
getEmployees(){
   return [
      {"id": 1, "name": "Andrew", "age": 30},
      {"id": 2, "name": "Sophia", "age": 31},
      {"id": 3, "name": "Cris", "age": 32},
      {"id": 4, "name": "David", "age": 14}
   ];
}
```

**2 - Registering (Hierarchical DI in Angular)**
- AppModule >> AppComponent >> EmpList, EmpDetail

- The right is to register the service on the AppModule (app.module.ts);
```
import { EmployeeService } from './employee.service';
```

```
providers: [EmployeeService]
```

**3 - Mentioning the service on the classes you want**
```
constructor(private _employeeService: EmployeeService) { }

//Called once the component is initialized
ngOnInit() {
   this.employees = this._employeeService.getEmployees();
}
```

**HTTP and Observables**
- Our service is hardcoded, we need to use HTTP;
- Both of our components listen from the employee service;
- The service is going to get from HTTP request and get a observable;
- The HTTP is going to request the Database and get a response;

**Observables** - A sequence of items that arrives asynchronously over time
- Source sends an information to the Newspaper company (Database);
- Newspaper company translates and converts the info to the final houses (Employee Service);
- Only the houses that are subscribed are going to receive the news (Emp. List; Emp. Details);
- HTTP call = single item
- HTTP response = single item;

**We have 4 steps then**
- HTTP get request from EmpService;
- Receive the observable and cast it into an employee array;
- Subscribe the observable from EmpList and EmpDetails;
- Assign the employee to a local variable;

**HTTP Client Module for Angular 5**
- On the app.module.ts:
```
import { HttpClientModule } from '@angular/common/http';
```
```
imports: [HttpClientModule]
```

- On the employee.service.ts:
```
import { HttpClient } from '@angular/common/http';
```

```
private _url: string = "/assets/data/employees.json";

constructor(private http: HttpClient) { }

getEmployees(){
  return this.http.get(this._url);
}
```

- Now we create an interface called "employee.ts"
```
export interface IEmployee{
    id: number,
    name: string,
    age: number
}
```

- Go back to the employee.services.ts and add:
```
import { IEmployee } from './employee';
import { Observable } from 'rxjs/Observable';
```

```
getEmployees(): Observable<IEmployee[]>{
  return this.http.get<IEmployee[]>(this._url);
}
```

- Now we're gonna subscribe the components
- On the employee-list.component.ts and on the employee-detail.component.ts:
```
this._employeeService.getEmployees().subscribe(data => this.employees = data);
```

**HTTP Error Handling**
- We use the catch operator, throw and HttpErrorResponde on the service file:

```
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import 'rxjs/add/operator/catch';
import 'rxjs/add/observable/throw';
```

- Then we edit the method on the employee.service.ts:
```
getEmployees(): Observable<IEmployee[]>{
  return this.http.get<IEmployee[]>(this._url)
                    .catch(this.errorHandler);
}

errorHandler(error: HttpErrorResponse){
  return Observable.throw(error.message || "Server Error");
}
```

- On the employee-list.component.ts:

```
public errorMsg;

ngOnInit() {
    this._employeeService.getEmployees()
      .subscribe(data => this.employees = data,
                error => this.errorMsg = error);
  }
```

- And we bind it at the view:
```
<h3>{{errorMsg}}</h3>
```

**Routing and Navigation**
- We are going to create a new project to do this;
- We will have two buttons to navigate between different views (Departments and Employees) changing the URL;

**Steps to do:**
1. Create a new project with angular routing option;
2. Generate department and employees list components;
3. Configure the routes;
4. Add buttons and use directives to navigate;

- To create a project with routing:
```
ng new projectname --routing
```

- If we want to add routing to an existing application:
Manipulate the index.html and under the head tag:
```
<base href="/">
```

- In the app folder, create the file app-routing.module.ts
```
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

const routes: Routes = [];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

- Then we import on the app.module.ts
```
imports: [AppRoutingModule]
```

- Now we're going to starting creating components to the application:
```
ng g c department-list -it(inline template) -is (inline style)
ng g c employee-list -it(inline template) -is (inline style)
```

- Now we config the routes on app-routing-module.ts (Each route is a object):
```
import { DepartmentListComponent } from './department-list/department-list.component';
import { EmployeeListComponent } from './employee-list/employee-list.component';

const routes: Routes = [
  { path: 'department', component: DepartmentListComponent },
  { path: 'employees', component: EmployeeListComponent }
];
```

- We will have to call them twice if we don't make an array to export for app.module.ts. Then we have to create it on app-routing-module.ts:
```
export const routingComponents = [DepartmentListComponent, EmployeeListComponent];
```

- We go to the app.module.ts and add only the new array, so that way we just have to import routes once:
```
import { AppRoutingModule, routingComponents } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent,
    routingComponents
  ],
  imports: [
    BrowserModule,
    AppRoutingModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
```

- In the app.component.html, we can see the tag <router-outlet></router-outlet> where the views are going to be placed;
- Let's add some buttons:
- Now we go to the app.component.html and add the HTML to call the routes using routerLink. The routerLinkActive is a CSS class to change to button style:
```
<a routerLink="/departments" routerLinkActive="active">Departments</a>
<a routerLink="/employees" routerLinkActive="active">Employees</a>
```

**Wildcard Routes (It has to be the LAST ONE)**
- We create a new component to generate the wildcard;
- In the app-routing.module.ts:
```
import { PageNotFoundComponent } from './page-not-found/page-not-found.component';
{ path: '**', component: PageNotFoundComponent }
```

- We have to create some default route for not getting the not found message:
```
{ path: '', component: DepartmentListComponent}
```

- Or instead of specifing the component, we can make it redirect:
```
//{ path: '', redirectTo: '/departments', pathMatch: 'prefix'},
{ path: '', redirectTo: '/departments', pathMatch: 'full'},
```

- Prefix matches only a piece of the url;
- Full matches the entire url typed;

**Route Parameters**
- In the department list, we're going to have our languages such as: Angular, Node, MongoDB, Ruby, etc;
- We're going to call the language on the department detail through the route parameter;

- The url on the app-routing-module.ts is going to be:
```
{ path: 'departments/:id', component: DepartmentDetailComponent},
```

- On the department-list.component.ts:
```
import { Router } from '@angular/router';
```
```
constructor(private router: Router) { }
```
```
onSelect(department){
   this.router.navigate(['/departments', department.id]);
}
```

- On it's HTML:
```
<li (click)="onSelect(department)" 
```

- How do we read this paratemer now?
- On the department-details.component.ts:
```
import { ActivatedRoute } from '@angular/router';
constructor(private route: ActivatedRoute) { }
```

```
public departmentId;
ngOnInit() {
    let id = parseInt(this.route.snapshot.paramMap.get('id'));
    this.departmentId = id;
}
```

```
<p>You selected the department with the id number = {{departmentId}}</p>
```

**paramMap Observable**
- We're going to add a previous and next button to the route navigation

- HTML Content:
```
<a (click)="goPrevious()">Previous</a>
<a (click)="goNext()">Next</a>
```
- On the JS File:
```
import { Router } from '@angular/router';
constructor(private router: Router) { }


goPrevious() {
 let previousId = this.departmentId - 1;
 this.router.navigate(['/departments', previousId]);
}

goNext() {
 let nextId = this.departmentId + 1;
 this.router.navigate(['/departments', nextId]);
}
```

- Angular reuses the view, so it won't work yet, we need to use the observable:
```
ngOnInit() {
 //let id = parseInt(this.route.snapshot.paramMap.get('id'));
 //this.departmentId = id;
 
 this.route.paramMap.subscribe((params: ParamMap) => {
  let id = parseInt(params.get('id'));
  this.departmentId = id;
  });
 }
```

**Optional Route Parameters (parameter that does not effect our view)**
- HTML (department detail):
```
<div>
  <button (click)="goToDepartments()">Back</button>
</div>
```

- JS (department detail)(The key is here when we pass the selected id inside a dictionary then the URL will be modified):
```
goToDepartments() {
 let selectedId = this.departmentId ? this.departmentId : null;
 this.router.navigate(['/departments', {id: selectedId}]);
}
```

- JS (Department List):
```
import { Router, ActivatedRoute, ParamMap } from '@angular/router';

```

- The bind class on the LI
```
[class.selected]="isSelected(department)
```

```
constructor(private router: Router, private route: ActivatedRoute) { }

ngOnInit() {
  this.route.paramMap.subscribe((params: ParamMap) => {
  let id = parseInt(params.get('id'));
  this.selectedId = id;
  });
}

isSelected(department){
  return department.id === this.selectedId;
}
```

**Relative Navigations**
The relative ones are used to make routes dynamic if we want to change them on the route module
```
{ path: '', redirectTo: '/department-list', pathMatch: 'full'},
{ path: 'department-list', component: DepartmentListComponent },
{ path: 'department-list/:id', component: DepartmentDetailComponent}
```

```
this.router.navigate([department.id], {relativeTo: this.route}); //This is appending to the url independent of what is the current url

this.router.navigate(['../', {id: selectedId}], {relativeTo: this.route});
```

**Child Routes**
- Some routes can only be viewed with some other routes;
- Details of a selected department;
- We created two another components: Department Overview and Department Contact;

- On the app routing module, we're going to create the children routes
```
import { DepartmentOverviewComponent } from './department-overview/department-overview.component';
import { DepartmentContactComponent } from './department-contact/department-contact.component';

{
  path: 'departments/:id',
  component: DepartmentDetailComponent,
  children: [
    { path: 'overview', component: DepartmentOverviewComponent},
    { path: 'contact', component: DepartmentContactComponent }
 ]
}


export const routingComponents = [
                                  DepartmentListComponent,
                                  EmployeeListComponent,
                                  PageNotFoundComponent,
                                  DepartmentDetailComponent,
                                  DepartmentOverviewComponent,
                                  DepartmentContactComponent
                                 ];
```

- On the department detail component HTML:
```
<p>
  <button (click)="showOverview()">Overview</button>
  <button (click)="showContact()">Contact</button>
</p>
<router-outlet></router-outlet>
```

- On the department detail JS:
```
showOverview() {
  this.router.navigate(['overview'], {relativeTo: this.route});
}

showContact() {
  this.router.navigate(['contact'], {relativeTo: this.route});
}
```