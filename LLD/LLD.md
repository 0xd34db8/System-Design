# What is LLD?

> application of DSA in designing the `skeleton` of an application

**Ans.** The design of the internal `skeleton` of an application by identifying classes/objects, their relationships, data flows and how DSA solutions plug into this structure.

| **DSA**                                 | **LLD**                                                                               |
| --------------------------------------- | ------------------------------------------------------------------------------------- |
| Solves isolated problems.               | Determines which objects exist in the system and how they interact, then applies DSA. |
| Eg: Find the shortest path in an array. |                                                                                       |

**eg:** Building "Quick Ride" ride-booking app.

### LLD-first approach:

1. **Entity Identification:** objects: `USER`, `Rider`, `Location`, `Notif Service`, `Payment gateway`, etc.
2. **Define relationships & Interactions:**
   - How `USER` & `Rider` connect via `location`
   - How `notification service` & `Payment gateway` integrate
3. **Non-functional concerns:**
   - **Data Security:** Protect personal info
   - **Scalability:** Architect code to handle millions of users without performance collapse
4. **Apply DSA:**
   - Embed shortest path algo & driver-matching heap inside this object oriented framework.

---

### The 3 pillars of LLD:

1. **Scalability:** Code structure should allow rapid, low-effort expansion (adding servers, features).
2. **Maintainability:**
   - New features shouldn't break existing ones
   - Code should be easy to debug & locate bugs.
3. **Reusability:** Write loosely coupled, "plug-and-play" modules (generic notification or matching algos usable across apps)

---

### LLD vs HLD:

| DSA     | LLD (Skeleton)                                                                           | HLD (Architecture)                                             |
| :------ | :--------------------------------------------------------------------------------------- | :------------------------------------------------------------- |
| (Brain) | <br>• Object models<br>• Class diagrams<br>• Code Organization<br>• application of algos | <br>infrastructure,<br>tech stack,<br>DBs,<br>Servers,<br>cost |

**HLD**

- focuses on system architecture, not code structure
- Tech Stack (choice of language/framework)
- Database: SQL/NoSQL/Hybrid
- Server Scaling & Deployment: Auto scaling, load balancers, cost optimization on AWS/GCP
- Cost considerations: Minimizing cloud/server expenses per load.
