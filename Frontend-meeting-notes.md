2023 Sept 5

How to add Pyodide to the window for experimentation:
```
declare global {
    interface Window { pydd: any; }
}

(add below after pyodide await in root.tsx)
window.pydd = window.pyodide || {};
```

2023 Aug 30
## Frontend-Pyodide Questions
- How to manage the state of loading and errors of Pyodide (useFetcher?, router's [useActionData](https://remix.run/docs/en/main/hooks/use-action-data), useLoaderData)
- How to retain the pyodide globals between react re-renders and 
    - Not for now: maybe page refreshes (in Remix backend server?).
- Not for now: caching Pyodide WASM Module and NumPy so it doesn't re-download.