This is the page for info about the [Search My Backyard](https://demos.aninternetpresence.net/search-my-backyard) web app. The current version that is live is based on [KnockoutJS](https://knockoutjs.com/). The new one uses [Vite](https://vitejs.dev/), [Inertia](https://inertiajs.com/), and [React](https://reactjs.org/).

# Setup and Configuration

The [original blade layout](https://github.com/enderandpeter/aip-demos/blob/master/resources/views/layouts/search-my-backyard.blade.php) is still used, to start loading this app. The [main template](https://github.com/enderandpeter/aip-demos/blob/36-search-my-backyard-in-react/resources/views/search-my-backyard.blade.php), however, uses Inertia to load the app's main content.

[vite.config.js](https://github.com/enderandpeter/aip-demos/blob/36-search-my-backyard-in-react/vite.config.ts) is also setup to load this app's content via [searcy-my-backyard.tsx](https://github.com/enderandpeter/aip-demos/blob/36-search-my-backyard-in-react/resources/js/search-my-backyard.tsx). This file is based on Vite and Laravel's recommendation for a React app for Laravel.

The server configuration involves setting the SSH key and cert. I have not had success getting the setup to work without this. The hostname the app is on must also be provided. These settings are coming from `resources/js/config.js`, but I should look into one of the tools that connects Laravel ENV variables to the frontend.

I tried [this strategy](https://laravel.com/docs/9.x/vite#environment-variables), but the feature is not yet loaded when vite.config.js is read. You can get Laravel ENV vars in other parts of the Inertia app in this manner, though.