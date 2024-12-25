## What to test?

When testing React components, you should focus on **testing the component's behavior**.

This means you should test what the component does (behavior), not how it does it (implementation details). Implementation details can change, and you don't want your tests to **break when you refactor** your code.

## Types of rendering

There are two types of rendering in React testing:

### *Shallow* rendering

Shallow rendering is a technique used to **render a component one level deep** and assert facts about what its render method returns, without worrying about the behavior of child components.

Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components. But be careful to **not test implementation details**, as this can make your tests brittle.

### *Full* rendering

Full rendering, also referred to as deep rendering, involves **rendering the full component tree**, including all child components and their descendants. This method provides a more comprehensive testing environment because it simulates the component's actual behavior in a real-world application. However, it can be **slower** than shallow rendering and may require additional setup.

## Test structure

When writing tests for React components, you should follow a **three-step process**:

1. **Arrange**: Set up the component and any dependencies.
2. **Act**: Render the component and perform any actions.
3. **Assert**: Check that the component behaves as expected.

Here's an example of a test structure for a React component:

``` tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import MyComponent from './MyComponent';

describe('MyComponent', () => {
  it('should render the component', () => {
    // Arrange
    render(<MyComponent />);

    // Act
    const button = screen.getByRole('button');
    userEvent.click(button);

    // Assert
    expect(screen.getByText('Hello, world!')).toBeInTheDocument();
  });
});
```