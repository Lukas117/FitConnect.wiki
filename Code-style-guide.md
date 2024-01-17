# Svelte Code Style Guide

## 1. Indentation and Formatting

- Use 2 spaces for indentation.
- Keep lines under 80 characters.

## 2. Components

- Use PascalCase for Svelte component names.
- Components should have a single responsibility and be focused on a specific task or UI element.

## 3. Template Syntax

- Use double curly braces `{{ }}` for JavaScript expressions in templates.
- Place HTML attributes on new lines for readability.
- Avoid unnecessary ternary expressions in templates.
  ```svelte
  <!-- Good -->
  <img
    src="{imageUrl}"
    alt="{imageAlt}"
  />

  <!-- Avoid -->
  <img src="{condition ? 'true.jpg' : 'false.jpg'}" alt="{imageAlt}" />
  ```

## 4. JavaScript

- Declare variables using `let` or `const` appropriately.
- Prefer destructuring assignment for multiple variable assignments.
  ```svelte
  <!-- Good -->
  <script>
    let name = 'John';
    const age = 30;

    // Destructuring assignment
    let { firstName, lastName } = person;
  </script>

  <!-- Avoid -->
  <script>
    var name = 'John';
    var age = 30;
  </script>
  ```

## 5. Event Handling

- Use Svelte's event handling syntax for event listeners.
  ```svelte
  <!-- Good -->
  <button on:click="{handleClick}">Click me</button>

  <!-- Avoid -->
  <button onclick="{() => handleClick()}">Click me</button>
  ```

## 6. Conditional Rendering

- Use `{#if}`, `{#else}`, and `{#each}` for conditional rendering and iterating.
  ```svelte
  <!-- Good -->
  {#if condition}
    <p>Condition is true</p>
  {:else}
    <p>Condition is false</p>
  {/if}

  <!-- Avoid -->
  {#if condition === true}
    <p>Condition is true</p>
  {/if}
  ```

## 7. Comments

- Use `<!-- -->` for HTML comments and `//` for JavaScript comments.
  ```svelte
  <!-- HTML Comment -->
  <!-- This is a comment -->

  <!-- JavaScript Comment -->
  <script>
    // This is a comment
  </script>
  ```

