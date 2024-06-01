# CoreUI Theme Integration

After creating a new Rails application from scratch, follow these steps to integrate an admin theme into your Rails application. In this example, we will use the CoreUI free Bootstrap admin template. You can download this theme [here](https://coreui.io/product/free-bootstrap-admin-template/).

We will integrate the CoreUI theme by directly adding libraries via Yarn. If you use another theme, such as the Bootstrap admin theme, you can add dependencies with Yarn for that specific theme.

I will outline all the steps to integrate this theme with Rails 7. You can follow these steps for other themes as well.

1. Add the CoreUI Admin theme package to your project using Yarn:

`yarn add @coreui/coreui`

`yarn add @coreui/coreui-icons`

2. Import CoreUI JavaScript:

Open app/javascript/application.js and add the following lines:

`import '@coreui/coreui'`

`import * as CoreUIIcons from '@coreui/icons';`

3. Import CoreUI CSS:

Open app/assets/stylesheets/application.bootstrap.scss and add the following line to import CoreUI CSS:

`@import '@coreui/coreui/scss/coreui';`

This line loads all CoreUI CSS in your application. Now, we need some additional CSS used by this admin theme. Download the theme, locate dist/css/style.css, and create a new CSS file in your Rails application under app/assets/stylesheets/style.css. Import it in application.bootstrap.scss by adding this line:

`@import 'style';`

4. Precompile Assets:

After these settings, run the following command to compile all assets:

`rails assets:precompile`

Then, start the Rails server:

`rails server`

5. Add Pages:

You can now add all the pages you need to integrate.

6. Icon Integration:

Icons may not work initially. Follow these additional steps for icons:

* Create a new folder assets/icons.
* Copy all icon sprite files from your_rails_application/node_modules/@coreui/icons/sprites to the newly created assets/icons folder.

Use the icons in your view like this:

`<svg class="icon">
  <use xlink:href="<%= asset_path('coreui/sprites/free.svg') %>#cil-options"></use>
</svg>`

7. Image Integration:

Move all theme images to assets/images and use them in your view like this:

`<%= image_tag 'avatars/1.jpg', class: 'avatar-img' %>`

8. Sidebar Toggle Button:

If the toggle button on the left side doesn't work, add some custom JavaScript. Create a custom.js file in app/javascript and paste the following code:

```
import { Sidebar } from '@coreui/coreui'
    document.addEventListener('DOMContentLoaded', () => {
    const sidebarElement = document.querySelector('#sidebar');

    if (sidebarElement) {
    try {
      const sidebar = new Sidebar(sidebarElement);
      const toggleButton = document.querySelector('.header-toggler');
      const closeButton = document.querySelector('.close-btn'); // Adjust the selector to match your close button

      if (toggleButton) {
        toggleButton.addEventListener('click', () => {
          sidebar.toggle();
        });
      } else {
        console.error('Toggle button with class "header-toggler" not found.');
      }

      if (closeButton) {
        closeButton.addEventListener('click', () => {
          sidebar.hide();
        });
      } else {
        console.error('Close button with class "close-btn" not found.');
      }
    } catch (error) {
      console.error('Error initializing CoreUI Sidebar:', error);
    }
  } else {
    console.error('Sidebar element with ID "sidebar" not found.');
  }
  });
```

After adding this code, import the custom file in javascript/application.js:
`import './custom'`

By following these steps, you have integrated the CoreUI theme into your Rails application. You can now proceed to develop and customize your application pages as needed.
