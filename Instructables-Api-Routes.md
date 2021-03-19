# Instructables Backend API Routes

This is the backend API routes for the Instructables

[Skip to line 123](./Instructables-Api-Routes.md#L123)

### List all projects: GET /api/projects

This route returns all projects returning an id, referenced user, title, category_id, keywords, intro_img, intro.

Successful response:

```javascript
[
  Project: {
      id:1,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:2,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:3,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:4,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  }
]

```

### List projects of a category: GET /api/projects/:categoryId

This route returns all projects for a given category id, returning an id, referenced user, title, category_id, keywords, intro_img, intro.

Successful response:

```javascript
[
  Project: {
      id:1,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:2,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:3,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  }
]
```

### Get a single project: GET /api/projects/:projectId

This route returns all a single project for a given id

Successful response:

```javascript
{
      id:1,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
}
```

### List all comments for a given project: GET /api/comments/:projectId

This route returns a list of all the comments for a given project

Successful response:

```javascript
[
  Comment: {
    id: 1,
    comment: "This is a really cool projects, I made it and it came out so cool, highly recommend trying to do this cool project",
    User: {User Object},
    Category: {Category Object},
  },
  Comment: {
    id: 2,
    comment: "I agree, a really cool project, highly recommend this!!",
    User: {User Object},
    Project: {Project Object}
  }
]
```

### List all steps for a given project: GET /api/steps/:projectId

This route returns a list of all the steps for a given project

Successful response:

```javascript
[
  Step: {
    id: 1,
    step_count: 1,
    Project: {Project Object},
    step_img: "img-url",
    step: "First start by cracking the eggs into the bowl"
  },
  Step: {
    id: 2,
    step_count: 2,
    Project: {Project Object},
    step_img: "img-url",
    step: "Second, add in flour, sugar, and oil"
  },
  Step: {
    id: 3,
    step_count: 3,
    Project: {Project Object},
    step_img: "img-url",
    step: "Third, put in a baking pan and cook it at 435 degrees for 2 hours"
  }
]
```


### List Categories: GET /api/categories

This route returns all categories in the database, each with a name, titles, imgs, and description

Successful response:

```javascript
[
  Category: {
    id:1,
    name:"Cooking",
    titles: ["BBQ", "Dinner", "Lunches", "Gourmet"],
    imgs: ["img1-url", "img2-url", "img3-url", "img4-url", ],
    description: "Welcome to an awesome place to learn how to cook",
  },
  Category: {
    id:2,
    name:"Cooking",
    titles: ["BBQ", "Dinner", "Lunches", "Gourmet"],
    imgs: ["img1-url", "img2-url", "img3-url", "img4-url", ],
    description: "Welcome to an awesome place to learn how to cook",
  },
  Category: {
    id:3,
    name:"Cooking",
    titles: ["BBQ", "Dinner", "Lunches", "Gourmet"],
    imgs: ["img1-url", "img2-url", "img3-url", "img4-url", ],
    description: "Welcome to an awesome place to learn how to cook",
  }
]

```

### List all favorites: GET /api/favorites/:userId

This route returns a list of all the favorites for a given user

Successful response:

```javascript
[
  Project: {
      id:1,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:2,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  },
  Project: {
      id:3,
      User: {User Object},
      title: "Super Awesome Projects",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my really really really cool project that makes something really cool and usefull"
  }
]
```

### Get the details of a given user: GET /api/users/:userId

This route returns the user for the current user

Successful response:

```javascript
{
  id: 1,
  username: "EmollientSpy1",
  email: "emollientspy1@gmail.com",
  hashed_password: "alskdjgfalkdgsjlaksdgdjgalkagjd",
}
```

### Create a new project: POST /api/projects/:userId/:categoryId

This route creates a new project

The payload that you must send looks like this:

```javascript
{
  userId: 1,
  title: "My new project",
  category_id: 1,
  keywords: ["keyword1", "keyword2"]
  intro_img: "img-url",
  intro: "This is my new super awesome project I am creating"
}
```
Successful response is the newly created Project returned and looks like this:
```javascript
{
      id:5,
      User: {User Object},
      title: "My new project",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my new super awesome project I am creating"
  }
```

### Update an existing project: PUT /api/projects/:projectId

This route updates a Project matching the projectId in the route parameters

The payload that you must send looks like this:

```javascript
{
  userId: 1,
  title: "My new project edited",
  category_id: 1,
  keywords: ["keyword1", "keyword2"]
  intro_img: "img-url",
  intro: "This is my new super awesome project I am creating, but this time I decided to edit it"
}
```
Successful response is the newly created Project returned and looks like this:
```javascript
{
      id:5,
      User: {User Object},
      title: "My new project edited",
      Category: {Category Object},
      keywords:["keyword1", "keyword2"],
      intro_img: "img-url",
      intro: "This is my new super awesome project I am creating, but this time I decided to edit it"
  }
```

### Create a new step for a project: POST /api/steps/:projectId

This route creates a new step

The payload that you must send looks like this:

```javascript
{
  step_count: 1,
  project_id: 5,
  step_img: "img-url",
  step: "This is a new step that you should probably do"
}
```
Successful response is the newly created Step returned and looks like this:
```javascript
{
  id: 4,
  step_count: 1,
  project_id: 5,
  step_img: "img-url",
  step: "This is a new step that you should probably do"
}
```
### Create new steps for a projects: POST /api/steps/all/:projectId

This route creates a new step

The payload that you must send looks like this:

```javascript
{
  steps: [
    {
      step_count: 1,
      project_id: 5,
      step_img: "img-url",
      step: "This is a new step that you should probably do, and my first step"
    },
    {
      step_count: 2,
      project_id: 5,
      step_img: "img-url",
      step: "This is a new step again that you should probably do and my second one"
    },
    {
      step_count: 3,
      project_id: 5,
      step_img: "img-url",
      step: "This is a new step again again that you should probably do and my final one"
    }
  ]
}
```
Successful response is multiple newly created step returned and looks like this by getting all posts for the given project id:
```javascript
[
  {
    id: 52,
    step_count: 1,
    Project: {Project Object},
    step_img: "img-url",
    step: "This is a new step that you should probably do, and my first step"
  },
  {
    id: 53,
    step_count: 2,
    Project: {Project Object},
    step_img: "img-url",
    step: "This is a new step again that you should probably do and my second one"
  },
  {
    id: 54,
    step_count: 3,
    Project: {Project Object},
    step_img: "img-url",
    step: "This is a new step again again that you should probably do and my final one"
  }
]
```

### Update a step: PUT /api/steps/:stepId

This route updates a step

The payload that you must send looks like this:

```javascript
{
  step_count: 1,
  project_id: 5,
  step_img: "img-url",
  step: "This is my new edited step"
}
```
Successful response is the newly updated Step returned and looks like this:
```javascript
{
  id: 4,
  step_count: 1,
  project_id: 5,
  step_img: "img-url",
  step: "This is my new edited step"
}
```

### Update all steps for a given project id: PUT /api/steps/:projectId

This route updates all steps of a given project

The payload that you must send looks like this:

```javascript
{
  steps: [
    {
      step_count: 1,
      project_id: 5,
      step_img: "img-url",
      step: "First step edited"
    },
    {
      step_count: 2,
      project_id: 5,
      step_img: "img-url",
      step: "Second step edited"
    },
    {
      step_count: 3,
      project_id: 5,
      step_img: "img-url",
      step: "Third step edited"
    }
  ]
}
```
Successful response is the newly updated Step returned and looks like this:
```javascript
[
  {
    step_count: 1,
    Project: {Project Object},
    step_img: "img-url",
    step: "First step edited"
  },
  {
    step_count: 2,
    Project: {Project Object},
    step_img: "img-url",
    step: "Second step edited"
  },
  {
    step_count: 3,
    Project: {Project Object},
    step_img: "img-url",
    step: "Third step edited"
  }
]
```

### Create a new comment for a project: POST /api/comments/:userId/:projectId

This route creates a new comment

The payload that you must send looks like this:

```javascript
{
  comment:"This was a really cool project",
  upvotes: 0,
  user_id: 1,
  project_id: 5
}
```
Successful response is multiple newly created comment returned and looks like this:
```javascript
{
  id: 27,
  comment: "This was a really cool project",
  upvotes: 0,
  User: {User Object},
  Project: {Project Object}
}
```

### Add a new favorite for a user: POST /api/comments/:userId/:projectId

This route creates a favorited project for a given user

The payload that you must send looks like this:

```javascript
{
  user_id: 1,
  project_id: 5
}
```
Successful response is a newly added favorite returned and looks like this:
```javascript
{
  id: 15,
  User: {User Object},
  Project: {Project Object}
}
```

### Delete a single step: DELETE /api/steps/:stepId

This route deletes a step given a step id

Successful response is the step successfully being removed from the database

### Delete all steps of a project: DELETE /api/steps/:projectId

This route deletes all steps for a given project

Successful response is the steps successfully being removed from the database

### Delete all steps of a project and the project: DELETE /api/project/:projectId

This route deletes all steps for a given project as well as deleting the project as well

Successful response is the steps and project successfully being removed from the database

### Delete a comment: DELETE /api/steps/:commentId

This route deletes a comment given an id

Successful response is the comment successfully being removed from the database
