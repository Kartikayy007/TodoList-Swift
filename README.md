# To Do List iOS App

An application for managing a task list, developed using VIPER architecture.

## Functionality

- Display task list
- Add new tasks
- Edit existing tasks
- Delete tasks
- Search through tasks
- Mark tasks as completed
- Load data from API on first launch
- Local storage in CoreData
- Multi-threaded operation processing

## Architecture

The application is built using **VIPER architecture**:

- **View** - SwiftUI views
- **Interactor** - business logic and data work
- **Presenter** - data management between View and Interactor
- **Entity** - data models (CoreData)
- **Router** - navigation between screens

## Project Structure

```
To Do List/
├── Core/
│   ├── Models/
│   │   └── Task.swift
│   ├── Network/
│   │   ├── APIService.swift
│   │   └── TaskAPI.swift
│   └── Storage/
│       ├── CoreDataManager.swift
│       └── TaskStorage.swift
├── Modules/
│   ├── TaskList/
│   │   ├── TaskListView.swift
│   │   ├── TaskListPresenter.swift
│   │   ├── TaskListInteractor.swift
│   │   ├── TaskListRouter.swift
│   │   └── TaskListProtocols.swift
│   ├── TaskDetail/
│   │   ├── TaskDetailView.swift
│   │   ├── TaskDetailPresenter.swift
│   │   ├── TaskDetailInteractor.swift
│   │   ├── TaskDetailRouter.swift
│   │   └── TaskDetailProtocols.swift
│   └── AddTask/
│       ├── AddTaskView.swift
│       ├── AddTaskPresenter.swift
│       ├── AddTaskInteractor.swift
│       ├── AddTaskRouter.swift
│       └── AddTaskProtocols.swift
├── AppCoordinator.swift
├── Constants.swift
└── To_Do_ListApp.swift
```

## Screenshots
<p float="left"> <img src="screenshots/Screen-1.png" width="200" /> <img src="screenshots/Screen-2.png" width="200" /> <img src="screenshots/Screen-3.png" width="200" /> <img src="screenshots/Screen-4.png" width="200" /> <img src="screenshots/Screen-5.png" width="200" /> </p>

*Main screen -  Add task -  Editing -  Context menu -  Search*

## Technical Requirements

- iOS 15.0+
- Xcode 15.0+
- Swift 5.9+
- SwiftUI
- CoreData
- URLSession for network requests

## API

The application uses [DummyJSON API](https://dummyjson.com/todos) for loading initial data.

## Installation and Launch

1. Clone the repository
2. Open the project in Xcode 15
3. Select simulator or device
4. Press Run (⌘+R)

## Testing

The project includes Unit tests for main components of VIPER architecture:
