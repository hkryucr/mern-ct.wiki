```
{
    entities: {
     users: {
            1: {
                id: 1,
                username: "henry_ryu"
                boards: [106304831528398207103, 10530486152839D207105, 105304A31B68398207103],
                created_at: "2010-02-16",
            },
            2: {
                id: 2,
                username: "anson_chong"
                boards: [106304831528398207143, 10530486152839D207145, 105304A31B68398207104],
                created_at: "2010-02-16",
            }
        },
        boards: {
            1: {
                id: 1,
                name: "workshop",
                columns: [106304831528398107143, 10530486152839D207149],
                created_at: "2010-02-16",
            },
            2: {
                id: 2,
                name: "research",
                columns: [106304831528393332221, 10530486152839D207140],
                created_at: "2010-02-19",
            }
        },
        columns: {
            1: {
                id: 1,
                name: "to-dos",
                tasks: [306304832228393332221, 20530486152839D337140]
            },
            2: {
                ...
            },
        },
        tasks: {
            1: {
                id: 1,
                name: "first task",
                description: "This is the first task you have right now",
            },
            2: {
                id: 2,
                name: "second task",
                description: "This is the first task you have right now",
            },
        },
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 25 }
}

```