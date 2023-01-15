# Tailwind

- Tailwind essentially focuses on how items on a website should be displayed, rather than on the function of the item that is being styled (you do not need to write CSS in the traditional way).
- Why to use Tailwind:
    - Faster in building UI
    - No need to write CSS in the tradition way, since it uses something called utility-first framework (utility classes are easily understandable by the average person)

# Code

- Define all customizations in the `tailwind.config.js` file
    - Sections in this file have this default configuration: **[Github](https://github.com/tailwindlabs/tailwindcss/blob/master/stubs/defaultConfig.stub.js)**
    - Do not include css files in the config file; only include styles
- To learn more about configuration, theme, colors, spacings, layout styles, flex box...using Tailwind: **[Website](https://tailwindcss.com/docs/configuration)**

```jsx
div class="chat-notification">
  <div class="chat-notification-logo-wrapper">
    <img class="chat-notification-logo" src="/img/logo.svg" alt="ChitChat Logo">
  </div>
  <div class="chat-notification-content">
    <h4 class="chat-notification-title">ChitChat</h4>
    <p class="chat-notification-message">You have a new message!</p>
  </div>
</div>

<style>
  .chat-notification {
    display: flex;
    max-width: 24rem;
    margin: 0 auto;
    padding: 1.5rem;
    border-radius: 0.5rem;
    background-color: #fff;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
  }
  .chat-notification-logo-wrapper {
    flex-shrink: 0;
  }
  .chat-notification-logo {
    height: 3rem;
    width: 3rem;
  }
  .chat-notification-content {
    margin-left: 1.5rem;
    padding-top: 0.25rem;
  }
  .chat-notification-title {
    color: #1a202c;
    font-size: 1.25rem;
    line-height: 1.25;
  }
  .chat-notification-message {
    color: #718096;
    font-size: 1rem;
    line-height: 1.5;
  }
</style>
```

```jsx
<div class="p-6 max-w-sm mx-auto bg-white rounded-xl shadow-lg flex items-center space-x-4">
  <div class="shrink-0">
    <img class="h-12 w-12" src="/img/logo.svg" alt="ChitChat Logo">
  </div>
  <div>
    <div class="text-xl font-medium text-black">ChitChat</div>
    <p class="text-slate-500">You have a new message!</p>
  </div>
</div>
```

# Resources

- Tailwind CSS IntelliSense extension available for VS Code
- Tailwind completions available for JetBrains IDEs
- **[Website](https://tailwindcss.com/brand)** to learn more about Tailwind