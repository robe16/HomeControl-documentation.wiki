Example TV channels list json:

    {
        "channels": {
            "0": {
                "category": "Entertainment",
                "channels": {
                    "0": {
                        "name": "BBC ONE",
                        "listingsrc": {
                            "bleb": "bbc1"
                        },
                        "type": "tv",
                        "sd": {
                            "logo": "bbc_one.png",
                            "devicekeys": {
                                "tivo": 101
                            },
                            "freeview": true,
                            "virginmedia_package": ["M", "More", "M+", "L", "XL"]
                        },
                        "hd": {
                            "logo": "bbc_one_hd.png",
                            "devicekeys": {
                                "tivo": 108
                            },
                            "freeview": true,
                            "virginmedia_package": ["M", "More", "M+", "L", "XL"]
                        }
                    },
                    "1": {...},
                    "...": {...},
                    ...
                }
            },
            "1": {
                "category": "...",
                "channels": {...}
            },
            "...": {...},
            ...
        }
    }