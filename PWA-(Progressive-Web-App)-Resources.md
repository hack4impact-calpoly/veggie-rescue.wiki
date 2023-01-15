# What is a PWA?

- A way to make sure that websites can work on mobile.
    - mobile brings with it a bunch of edge-case weirdness, like loosing wifi.
- Basically used to make websites function more like native applications
    - Done through storing things in the browser cache and pushing them once wifi is connected.
- PWA checklist
    - [ ]  Needs to be HTTPS
    - [ ]  Mobile responsive
    - [ ]  App URL need to load offline
        - [ ]  Use a ServiveWorker.js file
    - [ ]  Web App Manifest file
    - [ ]  Must be fast and effecient (use lighthouse to audit and verify)
    - [ ]  Works cross-site
    - [ ]  Each page has a URL

# Manifest.js

[https://developer.mozilla.org/en-US/docs/Web/Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest) 

- Defines all the data that would be used if the app was opened on a non-browser
- Provides info about the web app so that the web app can be downloaded and used offline
    - Like a built in cache
- Manifests need to be deployed in an HTML <head> using a <link>

```html
<link rel="manifest" href="manifest.json">
```

# Service Worker (.js)

[https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Offline_Service_workers](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Offline_Service_workers)

[https://developers.google.com/web/ilt/pwa/introduction-to-service-worker](https://developers.google.com/web/ilt/pwa/introduction-to-service-worker)

[https://www.youtube.com/watch?v=wEPeaJgbIxQ](https://www.youtube.com/watch?v=wEPeaJgbIxQ)

- The program that does all the heavy lifting of making the site a PWA
- Can intercept traffic and get/store them in the cache.

In main.js (or the like)

```jsx
if ('serviceWorker' in navigator) { //checking if the broswer can handle SW.js
  navigator.serviceWorker.register('/service-worker.js')//path to SW.js
  .then(function(registration) {
    console.log('Registration successful, scope is:', registration.scope);
  })
  .catch(function(error) {
    console.log('Service worker registration failed, error:', error);
  });
}
```

You can also define the scope of the worker (i.e what it is able to act upon).

I think for our case, we will want it in the backend but not the frontend? So if we define the service worker where main is, we can path it to the backend for encapsulation purposes.

```jsx
navigator.serviceWorker.register('/app/service-worker.js', {
  scope: '/app'
});
```

In service worker:

```jsx
// Listen for install event, set callback
self.addEventListener('install', function(event) {
    // Perform some task
});

OR

self.addEventListener('install', event => {
	/*DO STUFF*/
});
```

## Precache

This is what will most likely run on the ‘install’ event. 

```jsx
const cacheName = 'static-shell-v1';
const resourcesToPrecache = [
	//All files that are needed to start
	//also pictures and whatnot
];
```

Back to above:

```jsx
self.addEventListener('install', function(event) {
   event.waitUntil(
		caches.open(cacheName)
			.then(function(cache) {
				return cache.addAll(resourcesToPrecache);
			})
	);
});
```

## Fetch Event

[https://developers.google.com/web/ilt/pwa/caching-files-with-service-worker](https://developers.google.com/web/ilt/pwa/caching-files-with-service-worker)

Interrupting a network request and trying to satisfy it via the cache.

```jsx
self.addEventListener('fetch', event => {
	event.respondWith(
		caches.match(event.request) || //try to match first
					 fetch(event.request)    //ask for network
	);
});
```

# Further Readings:

[https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)

[https://web.dev/progressive-web-apps/](https://web.dev/progressive-web-apps/)

Workbox library - can help with the initialization of all the .ts files we will need and handle lots of service worker overhead