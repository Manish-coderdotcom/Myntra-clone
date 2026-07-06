 Enhancements Implemented
🔍 Debounced Search
Integrated useSearchParams inside 
Navbar.jsx
 to sync the input box state directly with the URL search query.
Implemented a 500ms debounce that automatically:
Updates URL parameters in-place if on the /products page.
Redirects to /products?search=<query> if typing from home or other views.
Immediate trigger handler for Form Submit (Enter key) to bypass the delay.
📜 Server-Side Pagination & Infinite Scroll (Lazy Loading)
Refactored dbGetProducts in 
db.js
 to conditionally handle pagination metadata (currentPage, totalPages, totalProducts) using MongoDB calculations and local JSON fallback loops.
Supported custom backend multi-price range filtering using MongoDB $expr so price filtering works seamlessly alongside database-side paging.
Implemented an IntersectionObserver in 
ProductListing.jsx
 that monitors a footer trigger block and automatically loads the next page when the user scrolls down, appending them to the catalog grid.
🔒 JWT Route Protection & Role-Based Access Control
Created 
ProtectedRoute.jsx
 component to check authentication (user / loading) from React AuthContext.
Protected private routes /checkout and /admin in 
App.jsx
.
Updated 
Profile.jsx
 authentication handlers to generically navigate users back to their exact original request path (e.g. /checkout) after successful login/signup.
