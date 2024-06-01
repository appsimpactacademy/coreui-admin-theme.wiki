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

3.

