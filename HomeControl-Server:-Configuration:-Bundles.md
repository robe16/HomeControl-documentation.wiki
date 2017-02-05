Example bundles configuration json:

    {
        "accounts": {
            "nest": {
                "account_type": "nest_account",
                "details_public": {},
                "details": {
                    "tokenexpiry": "24/01/2027 22:21:19",
                    "token": "c.f7lcKL6sDT7QWI2wrG1g7sjTQpF0mw3gCcyx0123456789xx9Y55fsRTo3kk0rjXabcdefghiJKLMNopqrstUvWxyZ2A31RDvDQpvWYErbwFWnI3LpgLRR79hw2OYHj4yvvKorWYmgr7m0NA",
                    "state": "STATE",
                    "redirect_url": "https://firebase-apiserver13-tah01-iad01.dapi.production.nest.com:9553/"
                },
                "account_id": "nest",
                "account_name": "Nest"
            },
            "robs_icloud": {
                "account_name": "Rob's iCloud",
                "details_public": {},
                "account_type": "icloud_account",
                "details": {
                    "username": "",
                    "password": "",
                    "2factor": {
                        "2factor_required": "",
                        "2factor_choice": "",
                        "2factor_timestamp": ""
                    }
                },
                "account_id": "robs_icloud"
            }
        },
        "rooms": {
            "lounge": {
                "room_id": "lounge",
                "room_name": "Lounge",
                "devices": {
                    "tv": {
                        "device_id": "tv",
                        "details_public": {},
                        "details": {
                            "pairingkey": "012345",
                            "ipaddress": "192.168.0.x"
                        },
                        "device_type": "tv_lg_netcast",
                        "device_name": "LG TV"
                    },
                    "virgin": {
                        "device_id": "virgin",
                        "details_public": {
                            "package": [
                                "XL",
                                "movies_sky"
                            ]
                        },
                        "details": {
                            "mak": "0123456789",
                            "ipaddress": "192.168.0.x"
                        },
                        "device_type": "tivo",
                        "device_name": "Virgin Media"
                    }
                }
            }
        },
        "structure": {
            "structure_name": "Home",
            "structure_town": "Leeds",
            "structure_id": "home",
            "structure_postcode": "LS0 0XX"
        }
    }