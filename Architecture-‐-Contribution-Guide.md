## Overview of BloC Architecture in Hypha Wallet

The BloC (Business Logic Component) architecture in Flutter is designed to separate the presentation layer from the business logic, ensuring a clean and maintainable codebase. Here's an overview of the roles of various components within this architecture:

### 1. Views
Views are the UI components that render the application's visual elements. They are typically stateless and rely on BLoCs to manage their state.

- **Example**: [`HomeView`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/home_page/components/home_view.dart) displays the user interface for the home page.

### 2. Components
Components are reusable UI elements that can be embedded within views. They might include buttons, input fields, or custom widgets.

- **Example**: [`ScannerWidget`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/home_page/components/home_view.dart) is a component used in the `HomeView`.

### 3. Screens (Pages)
Screens or pages represent a complete screen of content, which is usually composed of multiple views and components.

- **Example**: [`BottomNavigationView`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/bottom_navigation/components/bottom_navigation_view.dart) manages the navigation between different screens.

### 4. BLoCs
BLoCs handle the business logic of the application. They receive events from the UI, process them, and update the UI by emitting new states.

- **Example**: [`HomeBloc`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/home_page/interactor/home_bloc.dart) handles events related to the home page, such as QR code scanning.

### 5. Interactors
Interactors folder contains BLoCs and events

### 6. Events
Events are inputs to a BLoC that trigger it to perform some logic and emit a new state. They represent user interactions or lifecycle events.

- **Example**: `_OnQRCodeScanned` in [`HomeBloc`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/home_page/interactor/home_bloc.dart) is an event triggered when a QR code is scanned.

### 7. States
States are outputs of a BLoC that represent parts of the UI. States are emitted by BLoCs in response to events and trigger UI updates.

- **Example**: [`HomeState`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/home_page/interactor/home_bloc.dart) represents the state of the home page UI.

### 8. Use Cases
Use cases encapsulate specific business rules or processes. They are often called by interactors to perform actions that reflect the application's core functionality.

- **Example**: [`GetUserTokensUseCase`](https://github.com/hypha-dao/hypha_wallet/blob/main/lib/ui/wallet/usecases/get_user_tokens_use_case.dart) retrieves the tokens associated with a user.

This architecture helps in maintaining a clean separation of concerns, making the code easier to manage and scale. Each component has a well-defined role, ensuring that the application remains modular and testable.