Example bundles configuration json:

    {
        "bindings": {
            "devices": {
                "groups": {
                    "lounge": {
                        "group_id": "lounge",
                        "group_name": "Lounge",
                        "devices": {
                            "tv": {
                                "device_type": "tv_lg_netcast",
                                "device_name": "LG TV",
                                "device_id": "tv",
                                "details_public": {},
                                "details": {
                                    "pairingkey": "012345",
                                    "ipaddress": "192.168.0.x"
                                }
                            },
                            "virgin": {
                                "device_type": "tivo",
                                "device_id": "virgin",
                                "device_name": "Virgin Media",
                                "details_public": {
                                    "package": ["XL", "movies_sky"]
                                },
                                "details": {
                                    "mak": "0123456789",
                                    "pin": "1234",
                                    "ipaddress": "192.168.0.x"
                                }
                            }
                        }
                    },
                    "nest": {
                        "group_id": "nest",
                        "group_name": "Nest",
                        "devices": {
                            "nest": {
                                "device_type": "nest_account",
                                "device_id": "nest",
                                "device_name": "Nest",
                                "details_public": {},
                                "details": {
                                    "tokenexpiry": "24/01/2027 22:21:19",
                                    "token": "c.f7lcKL6sDT7QWI2wrG1g7sjTQpF0mw3gCcyx0123456789xx9Y55fsRTo3kk0rjXabcdefghiJKLMNopqrstUvWxyZ2A31RDvDQpvWYErbwFWnI3LpgLRR79hw2OYHj4yvvKorWYmgr7m0NA",
                                    "state": "STATE",
                                    "redirect_url": "https://firebase-apiserver13-tah01-iad01.dapi.production.nest.com:9553/"
                                }
                            }
                        }
                    }
                }
            },
            "info_services": {
                "news": {
                    "enabled": true
                },
                "tvlistings": {
                    "enabled": true
                },
                "weather": {
                    "enabled": true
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