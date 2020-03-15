```
{
    entities: {
     users: {
            1: {
                id: 1,
                username: henryryu
                email: "henryryu@gmail.com",
                zipcode: "94538",
                birthday: "2020-02-26",
                foodRestriction: [105304831528398207103, 10530483152839D207105, 105304A31B28398207103],
                groups: [106304831528398207103, 10530486152839D207105, 105304A31B68398207103],
                monetaryRestriction: "$$$",
            },
            2: {
                id: 2,
                username: christhom
                email: "christhom@gmail.com",
                zipcode: "94277",
                birthday: "2010-02-16",
                foodRestriction: [105304831528398207104, 10530483152839D207155, 105304A31B28398204103],
                groups: [106304831528398207143, 10530486152839D207145, 105304A31B68398207104],
                monetaryRestriction: "$",
            }
        },
        businesses: {
            1: {
                id: 1,
                businessName: "Gary Danko",
                yelpUrl: "https://www.yelp.com/biz/gary-danko-san-francisco?adjust_creative=wpr6gw4FnptTrk1CeT8POg&utm_campaign=yelp_api_v3&utm_medium=api_v3_business_lookup&utm_source=wpr6gw4FnptTrk1CeT8POg",
                coordinateLatitude: "37.80587",
                coordinateLongitude: "-122.42058",
                categories: [106304831528398107143, 10530486152839D207149],
                hours: [406304831528398107143, 40530486152839D207149,....40530486152839D207140],
                phone: "+14157492060",
                reviewCount: 1000,
                price: "$$$$",
                rating: "4.5",
                zipcode: "93870",
                country: "US",
                state: "CA",
                city: "San Francisco",
                address1: "800 N Point St",
                address2: "",
                address3: "",
                isClosed: false,
            },
            2: {
                id: 2,
                businessName: "Blue Bottle",
                yelpUrl: "https://www.yelp.com/biz/blue-bottle-san-francisco?adjust_creative=wptTrk1CeT8POg",
                coordinateLatitude: "31.80587",
                coordinateLongitude: "-123.42055",
                categories: [106304831528398107143, 10530486152839D207149],
                hours: [406304831528398107143, 40530486152839D207149,....40530486152839D207140],
                phone: "+14157497890",
                reviewCount: 1000,
                price: "$$",
                rating: "4.0",
                zipcode: "94270",
                country: "US",
                state: "CA",
                city: "San Francisco",
                address1: "800 Battery St",
                address2: "",
                address3: "",
                isClosed: false,
            }
        },
        hours: {
            1: {
                id: 1,
                isOvernight: true,
                start: "0900",
                end: "1900",
                day: 0,
                businessId: 2
            },
            2: {
                id: 2,
                isOvernight: true,
                start: "0900",
                end: "1900",
                day: 1,
                businessId: 2
            },
            3: {
                id: 3,
                isOvernight: true,
                start: "0900",
                end: "1500",
                day: 2,
                businessId: 2
            }
        },
        categories: {
            1: {
                id: 1,
                name: "Coffee"
            },
            2: {
                id: 2,
                name: "Chinese"
            },
            3: {
                id: 3,
                name: "Maxican"
            },
        },
        categorizing: {
            1: {
                id: 1,
                businessId: 2,
                categoryId: 3
            },
            2: {
                id: 2,
                businessId: 1,
                categoryId: 5
            }
        },
        foodRestrictions: {            
            1: {
                id: 1,
                restriction: "vegetarian",
            },
            2: {
                id: 2,
                restriction: "gluten free",
            },
            3 : {
                id: 3,
                restriction: "vegan",
            },
        },
        foodRestricting: {            
            1: {
                id: 1,
                usedId: 2,
                foodRestrictionId: 3,
            },
            2: {
                id: 1,
                usedId: 1,
                foodRestrictionId: 3,
            },
        },
        groups: {
            1: {
                id: 1,
                groupName: "app academy",
                startTime: "04-01-2020 10am",
                endTime: "04-01-2020 1pm",
                users: [1231231231242, 1231231231434],
                foodRestriction: [1231231231442, 1231231331434],
                monetaryRestriction: "$$",
                isSplit: true,
                votedBusinesses: {
                   "1231231231242": 2,
                   "1231231231445": 1,
                }
            }
        }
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