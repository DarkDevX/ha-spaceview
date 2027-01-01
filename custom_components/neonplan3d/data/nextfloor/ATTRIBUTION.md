# NextFloor furniture pack attribution

The 43 original bundled furniture pack files in this directory are derived from
[therealMRBK/NextFloor](https://github.com/therealMRBK/NextFloor). The original 40 packs are from release v0.24.0,
commit 78ff73463aced51aa9e42d20e97e80872ed59699. Halloween and Winter & Christmas were added from release v0.31.0,
commit 51c6a05e516542e636530e089d2fa00d57df3b3c. The VIGOUR sanitary pack was added in
commit `80b9a945070aa130c98dbeb9b0b81d5ab26560a4`; its credited publisher `huepfer13` is retained. The 43 original
files contain 803 furniture models and are distributed under the MIT License.

Two community packs were added from
[therealMRBK/NextFloor-Plugins](https://github.com/therealMRBK/NextFloor-Plugins), commit
`3f5fad638366c13c5c51fe771f1a7658ab008db7`: Carport (`ca01`, one model) and Pergola (`perg01`, two models),
authored by Uwe. Their publisher attribution is retained, and their IDs are namespaced as `nextfloor.ca01` and
`nextfloor.perg01` to avoid collisions with user packs.

Four static community packs were added from NextFloor-Plugins commit
`0f2fc24822f408f21ae82655fcd9c4bca557316a`: IKEA Bedroom, Office, Kids & Outdoor
(`davvarn.ikea_bedroom_office`, 26 models, author Davvarn; SHA-256
`b44f7a4405d33a22991403a70c905b2417011b71522d9195c20d333f5de016ee`); IKEA Living Room, Storage & Dining
(`davvarn.ikea_living_dining`, 34 models, author Davvarn; SHA-256
`442514bd10b96db78d53a3dc242ce529817c56fd09aa8fa6c9ec563f9d8e92cc`); IKEA Display Cabinets & Vitrines
(`davvarn.ikea_vitrines`, 22 models, author Davvarn; SHA-256
`cc37b0dbfe5b1b47d2b19693b939d168384f7ad821aca0c9c8bd3c4b4923cecc`); and Shapes (`hugo.shapes`, 7 models,
author Hugo; SHA-256 `680762d44b12408cace4dd39b33921e03045123d7212258466e69184dcf1aa9b`). The source repository
states that shared community packs are MIT licensed; its root license is retained as `NextFloor-Plugins-LICENSE`.
Pack authorship remains in the converted `publisher` metadata and all community IDs are namespaced. These additions
bring the total to 49 bundled files with 895 furniture models.

One static community pack was added from NextFloor-Plugins commit
`69801e24235c5d67e0c480007a062563b1b30871`: Badheizkörper elegant
(`nextfloor.hugo.badheizkoerper`, one model, author and publisher Hugo, submitted by HugoMoeller, release 2; SHA-256
`215f21f491b193e4800f59ceeeea25b1a83ca18462ad790728e433a397739496`). The converted publisher metadata preserves the
original pack author.
The Open Edition now contains 50 bundled files with 896 furniture models.

One static community pack was added from NextFloor-Plugins commit
`48856fda9a56b8a6b85bc03ffacdeb014ada9437`: Occupancy sensors (`nextfloor.aod.sensors`, 14 models, author Area
Occupancy Detection, submitted by Hankanman, release 1; SHA-256
`8583302abd6cecb68485995e9a6d18fda62377743a92ab88d38b0bf4f72deb56`). The source `aod.sensors` ID is namespaced
to avoid collision with user packs. The existing NextFloor-Plugins MIT license covers community packs; the source
publisher remains in the converted metadata. The Open Edition now contains 51 bundled files with 910 furniture models.

Space View adapts these static models to its validated pack schema. Geometry, default part colors, and compatible
mount, light, vehicle, surface, and stair-opening metadata are retained. NextFloor-only controls and metadata,
including live climate, pet, household, cover movement, model color choices, switch buttons, uploaded meshes, and
picture textures, are not implemented; unsupported flags are omitted during conversion. No plugin code or external
GLB model files are included.

The Realistic preview look also adapts the shader in NextFloor v0.31.4,
commit a149d9dfb637d1c7cf6cf2752465fd33ca8010fc. Its six photo textures
come from Poly Haven (laminate_floor_02, marble_01, painted_plaster_wall,
roof_tiles_14, forrest_ground_01, plaster_grey_04), reduced to 512 px.
They are CC0; attribution is included as a courtesy. The adapted shader
code is distributed under the MIT license above.
