The guide that offered the most explanation is for React but thankfully the reason behind why it happens is the same regardless.


Mentions that the window object will be generated if there is a browser. But isn't the app running in the browser? Well, not after the second time. That's because your SSR app runs *twice*. The first on the browser, the second on the server and then the window variable disappears. So, you can't use `window` anymore.

What you want to do is use `window` after it runs in the browser the first time, and the second time make sure it doesn't try to run the code. in SvelteKit to check if the SSR app ran the first time, i.e. in the browser, you can use `onMount`. Which will let you run code regarding `window`.

The cool thing is you can also use [dynamic imports](https://joyofcode.xyz/sveltekit-window-is-not-defined) if your imports uses the `window` object. This means you can use those imports in an `onMount` call.

Refs
- https://stephencook.dev/blog/using-window-in-react-ssr/
- https://joyofcode.xyz/sveltekit-window-is-not-defined
- https://www.okupter.com/blog/sveltekit-window-is-not-defined