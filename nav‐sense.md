# nav-sense Wiki

**nav-sense** is a lightweight TypeScript library that provides simple keyboard navigation functionality for web applications. It enables users to navigate through focusable elements using Tab, Shift+Tab, and Enter keys while intelligently handling element visibility, obstruction, and dynamic DOM changes.

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Element Detection](#element-detection)
- [Event Handling](#event-handling)
- [Limitations](#limitations)
- [Examples](#examples)

## Features

### Core Navigation

- **Tab Navigation**: Move forward through focusable elements with Tab key
- **Shift+Tab Navigation**: Move backward through focusable elements with Shift+Tab
- **Enter Simulation**: Trigger click events on focused elements with Enter key
- **Cyclical Navigation**: Automatically loop from last element to first (and vice versa)

### Smart Element Detection

- **Visibility Filtering**: Only includes visible elements in navigation
- **Obstruction Detection**: Handles elements that might be covered by other elements
- **Scroll Container Awareness**: Includes obstructed elements if they're within unobstructed scrollable containers
- **Dynamic Updates**: Automatically refreshes element list when DOM changes occur

### Input Method Detection

- **Physical Keyboard Detection**: Distinguishes between physical keyboard and touch input
- **Callback Notifications**: Triggers callbacks when input method changes

### Customization

- **Custom Element Selectors**: Configure which elements should be focusable
- **Custom Ordering**: Define custom logic for element ordering
- **Boundary Configuration**: Set boundaries for scrollable container detection
- **Debug Mode**: Detailed logging for development and troubleshooting

## Installation

```bash
npm install nav-sense
```

## Quick Start

```typescript
import { init, destroy } from 'nav-sense';

// Basic initialization
init();

// Initialize with configuration
init({
  debug: true,
  onFocusChange: element => {
    console.log('Focused:', element);
  }
});

// Clean up when done
destroy();
```

## Configuration

The `NavSenseConfig` interface provides extensive customization options:

### NavSenseConfig Properties

#### `focusableSelectors?: string[]`

Defines which elements can receive keyboard focus.

**Default:**

```typescript
[
  'button:not([disabled])',
  'input:not([disabled]):not([tabindex="-1"])',
  '[tabindex="0"]:not([disabled])',
  'textarea:not([disabled])',
  'select:not([disabled])',
  'a[href]:not([disabled])',
  '[contenteditable]:not([disabled])',
  '[role="button"]:not([disabled])',
  '[role="link"]:not([disabled])',
  '[role="textbox"]:not([disabled])'
];
```

**Example:**

```typescript
init({
  focusableSelectors: ['button:not([disabled])', '.custom-focusable', '[data-keyboard-focusable]']
});
```

#### `boundarySelectors?: string[]`

Defines boundary elements for scrollable container traversal.

**Default:** `['#__layout', 'body']`

**Example:**

```typescript
init({
  boundarySelectors: ['#app', '.modal-container', 'body']
});
```

#### `onKeyboardToggle?: (hasPhysicalKeyboard: boolean) => void`

Callback invoked when physical keyboard detection changes.

**Example:**

```typescript
init({
  onKeyboardToggle: hasKeyboard => {
    if (hasKeyboard) {
      console.log('Physical keyboard detected');
    } else {
      console.log('Touch input detected');
    }
  }
});
```

#### `onFocusChange?: (element: Element | null) => void`

Callback invoked when focus changes to a new element.

**Example:**

```typescript
init({
  onFocusChange: element => {
    if (element) {
      element.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }
  }
});
```

#### `onEnter?: (element: Element | null) => void`

Callback invoked when Enter key is pressed.

**Example:**

```typescript
init({
  onEnter: element => {
    console.log('Enter pressed on:', element?.tagName);
  }
});
```

#### `customOrder?: (elements: Element[]) => Element[]`

Function to define custom element ordering logic.

**Example:**

```typescript
init({
  customOrder: elements => {
    // Put buttons first, then inputs, everything else last
    const buttons = elements.filter(el => el.tagName === 'BUTTON');
    const inputs = elements.filter(el => el.tagName === 'INPUT');
    const others = elements.filter(el => !['BUTTON', 'INPUT'].includes(el.tagName));
    return [...buttons, ...inputs, ...others];
  }
});
```

#### `debug?: boolean`

Enable detailed console logging for development.

**Default:** `false`

#### `shouldHandleKey?: (event: KeyboardEvent) => boolean`

Custom key handler for conditional behavior.

**Example:**

```typescript
init({
  shouldHandleKey: event => {
    // Skip nav-sense when modal is open
    if (isModalOpen) {
      return false;
    }
    return true;
  }
});
```

## API Reference

### Core Functions

#### `init(config?: NavSenseConfig): void`

Initialize nav-sense with optional configuration.

#### `destroy(): void`

Clean up event listeners and reset state.

#### `simulateTab(): Element | null`

Programmatically simulate Tab key navigation. Returns the newly focused element or null.

#### `simulateShiftTab(): Element | null`

Programmatically simulate Shift+Tab key navigation. Returns the newly focused element or null.

#### `simulateEnter(): Element | null`

Programmatically simulate Enter key press. Returns the clicked element or null.

### Utility Functions

#### `updateFocusableElements(): void`

Manually refresh the list of focusable elements. Useful after dynamic DOM changes.

#### `resetFocusableElements(): void`

Clear the cached list of focusable elements.

#### `getFocusableElementsList(): readonly Element[]`

Get the current list of focusable elements.

#### `getHasPhysicalKeyboard(): boolean`

Check if physical keyboard input has been detected.

#### `setFocus(element: Element): boolean`

Attempt to set focus on a specific element. Returns true if successful.

### Element Detection Functions

#### `isVisible(element: Element): boolean`

Check if an element is visible on screen.

#### `isScrollable(element: Element): boolean`

Check if an element has scrollable overflow.

#### `isUnobstructed(element: Element): boolean`

Check if an element is unobstructed from view.

#### `findScrollableContainer(element: Element): HTMLElement | null`

Find the nearest scrollable container ancestor of an element.

#### `isInsideUnobstructedScrollContainer(element: Element): boolean`

Check if an element is inside an unobstructed scrollable container.

## Element Detection

nav-sense uses sophisticated logic to determine which elements should be included in keyboard navigation:

### Visibility Check

Elements must be visible on screen:

- Width and height > 0
- `visibility` ≠ `'hidden'`
- `display` ≠ `'none'`

### Obstruction Detection

Elements are checked for obstruction using center-point detection:

- If unobstructed: included in navigation
- If obstructed: included only if inside an unobstructed scrollable container

### Dynamic Updates

A MutationObserver monitors DOM changes and automatically resets the focusable elements list when:

- Child elements are added or removed
- Subtree modifications occur

## Event Handling

nav-sense intercepts keyboard events at the document level with capture phase:

### Supported Keys

- **Tab**: Forward navigation
- **Shift+Tab**: Backward navigation
- **Enter**: Click simulation

### Event Prevention

All handled keyboard events are prevented from default behavior to avoid conflicts with browser navigation.

### Touch Detection

Touch events are monitored to differentiate between physical keyboard and touch input methods.

## Limitations

### Browser Compatibility

- Requires modern browsers with MutationObserver support
- Uses ES6+ features (requires transpilation for older browsers)

### Navigation Scope

- **Limited Key Support**: Only handles Tab, Shift+Tab, and Enter keys
- **No Arrow Navigation**: Does not provide arrow key navigation patterns
- **No Focus Trapping**: Does not implement modal focus containment
- **No Hierarchical Navigation**: Treats all focusable elements in a flat list

### Element Detection

- **Simple Obstruction Detection**: Uses center-point check only (may miss partially obstructed elements)
- **Performance Impact**: DOM queries on every navigation can be expensive for large DOMs
- **Static Boundary Detection**: Boundary selectors are not dynamically evaluated

### Click Simulation

- **Method Assumption**: Assumes elements with click methods are clickable
- **Event Limitations**: Only triggers click events, not other interaction patterns
- **No Context Awareness**: Cannot handle context-specific click behaviors

### Focus Management

- **No State Persistence**: Does not remember focus state across DOM changes
- **Limited Focus Validation**: Basic focus success detection only
- **No Focus History**: Cannot navigate back to previously focused elements

### Configuration Constraints

- **Static Configuration**: Configuration changes require reinitialization
- **Selector Limitations**: Relies on CSS selector capability and performance
- **No Runtime Validation**: Invalid selectors may cause silent failures

## Examples

### Basic Virtual Keyboard Interface

```typescript
import { init, destroy } from 'nav-sense';

let isVirtualKeyboardShown = false;

init({
  debug: true,
  onKeyboardToggle: hasPhysicalKeyboard => {
    if (hasPhysicalKeyboard) {
      hideVirtualKeyboard();
    } else {
      showVirtualKeyboard();
    }
  },
  shouldHandleKey: event => {
    // Handle virtual keyboard navigation differently
    if (isVirtualKeyboardShown) {
      handleVirtualKeyboardNavigation(event);
      return false; // Skip nav-sense processing
    }
    return true; // Let nav-sense handle normally
  }
});

function hideVirtualKeyboard() {
  isVirtualKeyboardShown = false;
  // Hide virtual keyboard UI
}

function showVirtualKeyboard() {
  isVirtualKeyboardShown = true;
  // Show virtual keyboard UI
}

function handleVirtualKeyboardNavigation(event: KeyboardEvent) {
  // Custom virtual keyboard navigation logic
}
```

### Custom Element Filtering

```typescript
init({
  focusableSelectors: ['button:not([disabled])', '[data-focusable="true"]', '.interactive-card'],
  customOrder: elements => {
    // Priority order: primary buttons, secondary buttons, other elements
    const primary = elements.filter(el => el.classList.contains('btn-primary'));
    const secondary = elements.filter(el => el.classList.contains('btn-secondary'));
    const others = elements.filter(
      el => !el.classList.contains('btn-primary') && !el.classList.contains('btn-secondary')
    );
    return [...primary, ...secondary, ...others];
  },
  onFocusChange: element => {
    // Add visual focus indicator
    document.querySelectorAll('.nav-focused').forEach(el => el.classList.remove('nav-focused'));
    if (element) {
      element.classList.add('nav-focused');
    }
  }
});
```

### Debug and Development

```typescript
init({
  debug: true,
  onFocusChange: element => {
    console.log('Focus changed to:', element);
    if (element) {
      console.log('Element details:', {
        tag: element.tagName,
        id: element.id,
        classes: element.className,
        rect: element.getBoundingClientRect()
      });
    }
  },
  onEnter: element => {
    console.log('Enter key pressed on:', element);
  }
});
```

## Best Practices

1. **Always call destroy()** when cleaning up (e.g., component unmount)
2. **Use debug mode** during development to understand element detection
3. **Test with various input methods** (keyboard, touch) to ensure proper behavior
4. **Consider performance** when using complex selectors or large DOMs
5. **Implement proper focus indicators** for accessibility
6. **Handle edge cases** where no focusable elements exist
7. **Test dynamic content** to ensure proper DOM change handling
