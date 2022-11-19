This is the page for info about the [Search My Backyard](https://demos.aninternetpresence.net/search-my-backyard) web app. The current version that is live is based on [KnockoutJS](https://knockoutjs.com/). The new one uses [Vite](https://vitejs.dev/), [Inertia](https://inertiajs.com/), and [React](https://reactjs.org/).

# Setup and Configuration

## Blade Setup
The [original blade layout](https://github.com/enderandpeter/aip-demos/blob/master/resources/views/layouts/search-my-backyard.blade.php) is still used, to start loading this app. The [main template](https://github.com/enderandpeter/aip-demos/blob/36-search-my-backyard-in-react/resources/views/search-my-backyard.blade.php), however, uses Inertia to load the app's main content.

## vite.config.js
[vite.config.js](https://github.com/enderandpeter/aip-demos/blob/36-search-my-backyard-in-react/vite.config.ts) is also setup to load this app's content via [search-my-backyard.tsx](https://github.com/enderandpeter/aip-demos/blob/36-search-my-backyard-in-react/resources/js/search-my-backyard.tsx). This file is based on Vite and Laravel's recommendation for a React app for Laravel.

The server configuration involves setting the SSH key and cert. I have not had success getting the setup to work without this. The hostname the app is on must also be provided. These settings are coming from `resources/js/config.js`, but I should look into one of the tools that connects Laravel ENV variables to the frontend.

I tried [this strategy](https://laravel.com/docs/9.x/vite#environment-variables), appending `VITE` to ENV vars you want available in the frontend, but this feature is not yet loaded when vite.config.js is read. You can get Laravel ENV vars in other parts of the Inertia app in this manner, though.

[Bootstrap](https://getbootstrap.com/) is used to augment the frontend instead of Tailwind, for this project.

## Building and Running

In a local environment, `yarn dev` should be ran on the host machine. Errors occur when using this command in the container.

In any published environment, use `yarn build` to build the frontend files. Issue this command in the container.

In local development, you might notice unstyled HTML flicker before the true styled HTML. Fortunately, this does not happen with the built files.

# Developing

Originally, there was a goal to make this app run statically, without JS, to a great extent. Now, JS is relied on quite heavily. Most development of the app takes place in [Pages](https://github.com/enderandpeter/aip-demos/tree/36-search-my-backyard-in-react/resources/js/Pages), [redux](https://github.com/enderandpeter/aip-demos/tree/36-search-my-backyard-in-react/resources/js/redux), [Components](https://github.com/enderandpeter/aip-demos/tree/36-search-my-backyard-in-react/resources/js/Components), perhaps [Layouts](https://github.com/enderandpeter/aip-demos/tree/36-search-my-backyard-in-react/resources/js/Layouts).

Redux is used for state management. Currently, they strongly advice using [slices](https://redux.js.org/tutorials/essentials/part-2-app-structure#creating-slice-reducers-and-actions), as they call them. This updated approach helps to provide another essential data management feature called [memoization](https://en.wikipedia.org/wiki/Memoization).