Beyond the command line, SamwiseOS offers a rich suite of full-screen, interactive applications. These are not simple utilities; they are complete programs that provide graphical interfaces for complex tasks, from creative expression and document analysis to programming and interactive storytelling. This is where the power of the underlying system managers and command-line tools is brought together to create intuitive and powerful user experiences.

The entire application suite is built upon a shared, foundational framework defined by `app.js` and styled by `apps.css`.

#### **`app.js`**: The Application Blueprint

The `app.js` file defines the `App` class, which serves as the abstract base class for all full-screen graphical applications in SamwiseOS, such as the `EditorManager`, `PaintManager`, and `LogManager`. It establishes a fundamental contract that all applications must follow to interact correctly with the `AppLayerManager`.

- **What it does**: This file provides a blueprint for what it means to be an "application" in SamwiseOS. It ensures that all graphical apps have a consistent lifecycle and can be managed by the system in a predictable way.
    
- **How it works**: The `App` class is an **abstract class**, meaning it is not intended to be used directly but must be extended by other classes. It defines a set of methods that its subclasses are required to implement:
    
    - **`constructor()`**: The base constructor ensures that the `App` class itself cannot be instantiated directly, enforcing the abstract pattern.
        
    - **`enter(appLayer, options)`**: This is the application's entry point. The `AppLayerManager` calls this method when it's time to start the app. It is responsible for building the app's UI, attaching it to the `appLayer` DOM element, and setting up its initial state.
        
    - **`exit()`**: This method is called by the `AppLayerManager` or the app itself to perform cleanup. It is responsible for removing the app's UI from the DOM and resetting its internal state.
        
    - **`handleKeyDown(event)`**: This method provides a hook for the application to handle global keyboard events (like `Escape` to exit) when it is active.
        
- **Why it works**:
    
    - **Polymorphism and Consistency**: By requiring all applications to extend this base class, the `AppLayerManager` can treat them all identically. It doesn't need to know the specific details of the `EditorManager` versus the `PaintManager`; it just needs to know that it can call `enter()` to start it and `exit()` to close it.
        
    - **Clear Contract**: The abstract class defines a clear and simple contract for developers. Anyone wanting to create a new application for SamwiseOS knows exactly which methods they need to implement for it to integrate seamlessly with the rest of the system.
        
    - **Encapsulation**: It encourages good object-oriented design by encapsulating an application's logic within its own class, keeping its state and behavior separate from the rest of the OS.
        

#### **`apps.css`**: The Universal Style Guide

This file provides the shared visual DNA for all graphical applications, ensuring a consistent and cohesive look and feel across the entire operating system.

- **What it does**: It defines a set of standard CSS classes that create a common structural and stylistic foundation for all application windows.
    
- **How it works**: It defines the styles for the primary application container (`.app-container`), header (`.app-header`), main content area (`.app-main`), and footer (`.app-footer`). These classes are used by the `UIComponents.createAppWindow` factory to build the basic chrome for every application. Individual application stylesheets, like `editor.css` or `paint.css`, then extend these base styles with their own specific rules.
    
- **Why it works**: This shared stylesheet is a crucial component of the UI toolkit. It ensures that all applications have a consistent layout, color scheme, and typography, creating a professional and unified user experience. It also drastically reduces code duplication, as the common styles only need to be defined once in this central file.
    

---

## 📝 Samwise Edit

---

The SamwiseOS Editor is a sophisticated, full-screen application for text and code editing, built on a hybrid architecture that leverages both Python for state management and JavaScript for the user interface. It is a context-aware tool that adapts its features to the type of file being edited, offering a live Markdown preview, a sandboxed HTML preview, and a clean interface for other text-based files.

#### **`editor.py`** (Core Logic & State)

This Python module is the authoritative brain of the editor application, managing its state, especially the undo/redo history.

- **What it does**: It manages the entire state of the editor session's history, including the file's original content upon loading, and the undo and redo stacks.
    
- **How it works**: The `EditorManager` class in this file maintains `undo_stack` and `redo_stack` lists. When the JavaScript frontend sends new content, `push_undo_state` adds it to the stack. The `undo` and `redo` methods pop and push states between these two stacks, returning the new content state to the frontend. After a file is saved, `update_on_save` is called to reset the undo history with the newly saved content as the baseline.
    
- **Why it works**: Placing the state management in Python makes the editor's core logic robust and secure within the kernel. It cleanly separates the complex state changes of the undo/redo feature from the visual presentation.
    

#### **`editor_manager.js`** (Application Controller)

This JavaScript module acts as the controller, managing the editor's UI state and communication between the UI and the Python kernel.

- **What it does**: It manages the client-side state of the editor, including the current file path, whether it has unsaved changes (`isDirty`), word-wrap settings, and the current view mode (e.g., 'edit', 'split', 'preview').
    
- **How it works**: It initiates the editor by calling the Python `editor.py` `load_file` method. User actions, like typing, trigger callbacks that update the client-side state (e.g., setting `isDirty` to true) and send requests to the Python kernel (e.g., calling `push_undo_state` on a debounce timer). It handles the logic for saving the file by calling `FileSystemManager.createOrUpdateFile` and safely exiting by prompting the user via `ModalManager` if there are unsaved changes.
    
- **Why it works**: This manager cleanly separates the application's client-side logic from its visual representation and its core Python state. This makes the application responsive and easy to debug.
    

#### **`editor_ui.js`** (User Interface)

This script is responsible for building, rendering, and managing all the HTML elements that make up the editor's interface.

- **What it does**: It dynamically creates all the visual components of the editor—the title input, buttons, textarea, and preview pane—and handles updates to the UI based on state changes from the `EditorManager`.
    
- **How it works**: The `buildAndShow` function uses the `UIComponents.createAppWindow` toolkit to generate the standard application frame. It attaches event listeners that call callback functions in the `EditorManager`. The `renderPreview` function uses `marked.js` and `DOMPurify` for Markdown and a sandboxed `iframe` for HTML, ensuring safe and accurate live previews.
    
- **Why it works**: It perfectly encapsulates all aspects of the view layer. The `EditorManager` doesn't know about `divs` or `iframes`; it simply tells the UI "the content has changed," and the `EditorUI` knows exactly how to render that new state for the user.
    

#### **`editor.css`** (Stylesheet)

This file provides the visual styling for the editor application.

- **What it does**: It defines all the CSS rules for the editor's layout, colors, fonts, and component styles.
    
- **How it works**: It uses CSS variables from `main.css` for consistency and Flexbox to create the split-pane view. It contains specific styles for the preview pane (`.editor-preview`) to correctly render Markdown and HTML.
    
- **Why it works**: It isolates the editor's styles into a single, dedicated file, making the editor's appearance easy to change without affecting any other part of SamwiseOS.