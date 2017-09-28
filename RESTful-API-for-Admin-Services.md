(This is work in progress.  What appears below is a placeholder.)

`https://fndcatemp1.fnal.gov:3880/api/v1/alarms`
                                `?after=<number>`
                                `&before=<number>`
                                `&type=<string>`

`https://fndcatemp1.fnal.gov:3880/api/v1/alarms/map`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/billing/records`
                                `?pnfsid=<pnfsid>`
                                `&before=<string>`
                                `&after=<string>`

`https://fndcatemp1.fnal.gov:3880/api/v1/billing/histograms`
                                `?key=<string>`

`https://fndcatemp1.fnal.gov:3880/api/v1/billing/grid/description`

`https://fndcatemp1.fnal.gov:3880/api/v1/billing/grid/histograms`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/cells`

`https://fndcatemp1.fnal.gov:3880/api/v1/cells/addresses`

`https://fndcatemp1.fnal.gov:3880/api/v1/cells/<address>`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/id/<pnfsid>`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/namespace/<path>`
                                `?children=<boolean>`
                                `&locality=<boolean>`
                                `&locations=<boolean>`
                                `&qos=<boolean>`
                                `&limit=<number>`
                                `&offset=<number>`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/pools`
                                `?group=<string>`

`https://fndcatemp1.fnal.gov:3880/api/v1/pools/<pool>`
                                `?pnfsid=<pnfsid>`
                                `&info=<boolean>`
                                `&filestat=<boolean>`
                                `&queuestat=<boolean>`
                                `&movers=<boolean>`
                                `&p2ps=<boolean>`
                                `&flush=<boolean>`
                                `&stage=<boolean>`
                                `&remove=<boolean>`

`https://fndcatemp1.fnal.gov:3880/api/v1/pools/groups`

`https://fndcatemp1.fnal.gov:3880/api/v1/pools/groups/<group>`
                                `?cellinfo=<boolean>`
                                `&queueinfo=<boolean>`
                                `&spaceinfo=<boolean>`
                                `&filestat=<boolean>`
                                `&queuestat=<boolean>`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/restores`
                                `?token=<UUID>`
                                `&offset=<number>`
                                `&limit=<number>`
                                `&pnfisd=<pnfsid>`
`--------------------------------------------------------------------------------`
`https://fndcatemp1.fnal.gov:3880/api/v1/transfers`
                                `?token=<UUID>`
                                `&offset=<number>`
                                `&limit=<number>`
                                `&pnfisd=<pnfsid>`