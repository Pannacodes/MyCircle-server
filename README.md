# MyCircle · API

**REST API for [MyCircle](https://mycircle-ten.vercel.app), a private shared space where households, couples and friends organise tasks, activities and a shopping list.**

🔗 **Frontend:** [MyCircle-client](https://github.com/Pannacodes/MyCircle-client) · 📖 **Case study:** [anna-pili-portfolio.vercel.app/projects/mycircle](https://anna-pili-portfolio.vercel.app/projects/mycircle)

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat&logo=mongoose&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

---

## How it works

Every task, activity and shopping item stores the **group** it belongs to, and each group lists its **owners** and **members**. Privacy comes down to one question: *is this user a member of the item's group?*

- **Authentication:** passwords are checked against a strength rule and hashed with bcrypt. Login returns a JWT valid for 7 days.
- **`verifyToken`** middleware checks the JWT on protected routes.
- **`verifyGroupOwner`** middleware returns `403` unless the user owns the group.
- **Membership** is checked in the query itself (`Group.findOne({ _id, members: userId })`), so non-members get a `404`.
- **Deleting a group** also deletes its tasks, activities and shopping items, since MongoDB doesn't cascade deletes.

## Data models

| Model | Key fields |
|---|---|
| **User** | `username`, `email`, `password` (hashed), `profilePicture` |
| **Group** | `name`, `generalInfo`, `owners[]`, `members[]`, `enabledModules[]` |
| **Task** | `title`, `description`, `assignedTo`, `dueDate`, `completed`, `group`, `createdBy` |
| **Activity** | `title`, `description`, `category`, `date`, `location`, `participants[]`, `group`, `createdBy` |
| **Shopping** | `name`, `completed`, `group`, `createdBy` |

## API endpoints

All routes are prefixed with `/api`. 🔒 = requires `Authorization: Bearer <token>`; 👑 = group owners only.

### Auth
| Method | Route | Description |
|---|---|---|
| POST | `/auth/signup` | Create an account |
| POST | `/auth/login` | Log in and receive a JWT |
| GET | `/auth/verify` 🔒 | Verify the token and return the user |

### Groups
| Method | Route | Description |
|---|---|---|
| POST | `/groups` 🔒 | Create a group (creator becomes owner) |
| GET | `/groups` 🔒 | List my groups |
| GET | `/groups/:groupId` 🔒 | Group details |
| PUT | `/groups/:groupId` 🔒👑 | Edit a group |
| DELETE | `/groups/:groupId` 🔒👑 | Delete a group and its items |
| POST | `/groups/:groupId/members` 🔒👑 | Add a member by email |
| POST | `/groups/:groupId/owners/:userId` 🔒👑 | Promote a member to owner |
| DELETE | `/groups/:groupId/members/:userId` 🔒👑 | Remove a member |
| DELETE | `/groups/:groupId/leave` 🔒 | Leave a group |
| POST | `/groups/:groupId/modules` 🔒 | Enable a module |
| DELETE | `/groups/:groupId/modules/:moduleName` 🔒 | Disable a module |

### Tasks · Activities · Shopping
| Method | Route | Description |
|---|---|---|
| POST · GET | `/tasks` 🔒 | Create / list tasks |
| GET · PUT · DELETE | `/tasks/:taskId` 🔒 | Read / update / delete a task |
| POST · GET | `/activities` 🔒 | Create / list activities |
| GET · PUT · DELETE | `/activities/:activityId` 🔒 | Read / update / delete an activity |
| POST · DELETE | `/activities/:activityId/participants` 🔒 | Join / leave an activity |
| POST · GET | `/shopping` 🔒 | Add / list shopping items |
| PUT · DELETE | `/shopping/:shoppingId` 🔒 | Update / delete an item |

## Project structure

```
├── config/        # Global middleware (CORS, JSON parsing, logging)
├── db/            # MongoDB connection (serverless-friendly)
├── errors/        # Centralised error handling
├── middlewares/   # verifyToken, verifyGroupOwner
├── models/        # User, Group, Task, Activity, Shopping
├── routes/        # auth, group, task, activity, shopping
└── server.js
```

## Getting started

**Prerequisites:** Node.js 20+ and a MongoDB database (local or Atlas).

```bash
git clone https://github.com/Pannacodes/MyCircle-server.git
cd MyCircle-server
npm install
```

Create a `.env` file in the project root:

```env
PORT=5005
ORIGIN=http://localhost:5173
MONGODB_URI=mongodb://127.0.0.1:27017/mycircle
TOKEN_SECRET=your-long-random-secret
```

Then start the server:

```bash
npm run dev
```

The API runs at [http://localhost:5005](http://localhost:5005). `GET /` returns `"All good in here"` as a health check.

| Script | What it does |
|---|---|
| `npm run dev` | Start with auto-reload (`node --watch`) |
| `npm start` | Start the server |

## Known limitations and next steps

This is a learning project and isn't production-ready:

- Permission checks are written by hand in each handler and aren't fully consistent (the shopping routes skip the membership check, and enabling a module doesn't require ownership). **Next:** a shared `verifyGroupMember` middleware.
- No automated tests yet. **Next:** tests for authentication and permissions.
- When the last owner leaves, a random member is promoted. **Next:** let owners choose a successor.

## Author

**Anna Pili** · Full-stack web developer, Barcelona
[Portfolio](https://anna-pili-portfolio.vercel.app) · [GitHub](https://github.com/Pannacodes)
