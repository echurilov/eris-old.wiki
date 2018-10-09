```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: jupiter,
        password_digest: umcc00943259cu84,
        session_token: c9084u34890cu54,
        email: jupiter@pantheon.io,
      },
      2: {
        id: 2,
        username: athena,
        password_digest: cu48489r4du9drm89,
        session_token: g4984u8949u0c4j43,
        email: athena@pantheon.io,
      },
      3: {
        id: 3,
        username: hermes,
        password_digest: e8u9tfum8ft398uft,
        session_token: f58u92532498nf2n,
        email: hermes@pantheon.io,
      },
    },
    memberships: {
      1: {
        id: 1,
        member: 1,
        server: 1
      },
      2: {
        id: 2,
        member: 2,
        server: 1
      },
      3: {
        id: 3,
        member: 3,
        server: 1
      },
      4: {
        id: 4,
        member: 2,
        server: 2
      },
      5: {
        id: 5,
        member: 3,
        server: 2
      },
    },
    servers: {
      1: {
        id: 1,
        name: olympus,
        owner: 1
      },
      2: {
        id: 2,
        name: athens,
        owner: 2
      },
    },
    categories: {
      1: {
        id: 1,
        name: the-heavens,
        server: 1
      },
      2: {
        id: 2,
        name: mortal-realm,
        server: 1
      },
      3: {
        id: 3,
        name: the-underworld,
        server: 1
      },
      4: {
        id: 4,
        name: forum,
        server: 2
      },
    },
    channels: {
      1: {
        id: 1,
        name: the-cloud,
        category: 1
      },
      2: {
        id: 2,
        name: the-land,
        category: 2
      },
      3: {
        id: 3,
        name: the-sea,
        category: 2
      },
      4: {
        id: 4,
        name: styx,
        category: 3
      },
      5: {
        id: 5,
        name: debate,
        category: 4
      },
    },
    messages {
      1: {
        id: 1,
        author: 2,
        channel: 2,
        content: "hey all",
        timestamp: 1538634175
      },
      2: {
        id: 2,
        author: 1,
        channel: 2,
        content: "hi",
        timestamp: 153863454
      },
      3: {
        id: 3,
        author: 2,
        channel: 2,
        content: "what's going on?",
        timestamp: 1538634654
      },
      4: {
        id: 4,
        author: 3,
        channel: 2,
        content: "we were just talking about our favorite mortals",
        timestamp: 15386341789
      },
      5: {
        id: 5,
        author: 1,
        channel: 2,
        content: "like have you seen ganymede though",
        timestamp: 1538635021
      },
    },
    reacts: {
      1: {
        id: 1,
        user: 2,
        message: 5,
        emoji: ":fire:"
      },
      2: {
        id: 2,
        user: 3,
        message: 5,
        emoji: ":fire:"
      },
      3: {
        id: 3,
        user: 1,
        message: 5,
        emoji: ":smirking_face:"
      },
    },
    assignments: {
      1: {
        id: 1,
        user: 1,
        role: 1
      },
      2: {
        id: 2,
        user: 2,
        role: 2
      },
    },
    roles: {
      1: {
        id: 1,
        server: 1,
        name: admin
      },
      2: {
        id: 2,
        server: 3,
        name: schmuck
      },
      3: {
        id: 2,
        server: 2,
        name: admin
      },
    },
    friendships: {
      1: {
        id: 1,
        user: 1,
        friend, 3,
      },
      2: {
        id: 2,
        user: 2,
        friend: 3,
      }
    },
  },
  errors: {
    sessionErrors: ["Password does not match"],
    userErrors:["Email is already registered"],
    membershipErrors:["You are already a member of this server"],
    serverErrors:["This field is required"],
    channelErrors:["This field is required"],
    messageErrors: ["Messages are limited to 2000 characters"],
  },
  session: { currentUserId: 2 },
  ui: { 
    loading: true/false,
    modal: serverForm,
  },
}
```