```js
{
  entities: {
    users: {
      1: {
        id: 1,
        workEmail: "mmcgonagall@hogwarts.ac.uk",
        fullName: "Minerva McGonagall",
        photoUrl: "https://pixabay.com/photos/cat-red-cute-mackerel-tiger-sweet-1044750/",
        teamIds: [1, 11],    // via many-to-many association
      },
      2: {
        id: 2,
        workEmail: "hgranger@hogwarts.ac.uk",
        fullName: "Hermione Granger",
        photoUrl: null,
        teamIds: [12, 13],
      },
      3: {
        id: 3,
        workEmail: "llovegood@hogwarts.ac.uk",
        fullName: "Luna Lovegood",
        photoUrl: null,
        teamIds: [13],
      }
    },
    teams: {
      11: {
        id: 11,
        name: "Yule Ball Planning Committee",
        description: "",
        privacy: "Membership by Request",
        teamMemberIds: [1, 6, 30, 31],    // via many-to-many association
      },
      12: {
        id: 12,
        name: "S.P.E.W.",
        description: "",
        privacy: "Public to Organization",
        teamMemberIds: [2, 4, 5],
      },
      13: {
        id: 13,
        name: "Dumbledore's Army",
        description: "",
        privacy: "Hidden",
        teamMemberIds: [2, 3, 4, 5, 7, 8, 9, 10, 11, 12, 13, 33, 34, 37],
      }
    },
    projects: {
      13: {
        id: 13,
        name: "Annual House Elf Awareness Week",
        layout: "List",
        privacy: "Public to Team",
        creatorId: 2,    // check - do I need this info?
        teamId: 12,      // to consider - do I add this field to projects table?
      },
      14: {
        id: 14,
        name: "Dementor Defense Training Module",
        layout: "Board",
        privacy: "Private to Project Members",
        creatorId: 4,
        teamId: 13,
      }
    },
    tasks: {
      20: {
        id: 20,
        projectId: 13,
        assigneeId: 4,
        title: "Reserve great hall for keynote",
        dueDate: "5/23/2019",    // if this data type changes in schema, change here too?
        description: "",
      },
      21: {
        id: 21,
        projectId: 13,
        assigneeId: 5,   
        title: "Print posters",
        dueDate: "5/30/2019",
        description: "",
      },
      22: {
        id: 22,
        projectId: 14,
        assigneeId: 9,    
        title: "Draft lesson plan",
        dueDate: "5/27/2019",
        description: "",
      },
    }
  },
  ui: {
    loading: true/false, // haven't used this yet
    modal: "login"/"signup",
    navHeader: "project email"/"Home"/...,
  },
  errors: {
    session: "The username or password is not correct. Did you forget your password?", // does errors.session shape need to be an array?
  },
  session: { currentUserId: 19 }
}
```