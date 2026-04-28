## ProductsPage.jsx

- API Calls: 1
- Hardcoded URLs: 1
- Token retrievals: 1

Problem:
The API URL is hardcoded inside the component. If backend changes, multiple files must be updated.

---

## CartPage.jsx

- API Calls: 2
- Token retrievals: 2

Problem:
Authentication logic is repeated in multiple components, violating DRY principle.