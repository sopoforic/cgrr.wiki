# cgrr

This project just contains the common utility file for cgrr modules. The interesting stuff is all in the various subprojects.

# Subprojects (supported file formats)

Project                 | Supports                 | Notes
------------------------|--------------------------|------
[Archery][1]            | **Scores**               |
[Dangerous Dave][2]     | Tiles                    |
[Kobo Deluxe][3]        | **Scores**, **Profiles** |
[Mario's Picross][4]    | **Puzzles**              |
[Megapede][5]           | Scores, Resources        | Versions 1.2, 1.3c, 2.0c. Resource format unknown.
[Nintendo Game Boy][6]  | **Rom Headers**          |
[Nintendo Game Cube][7] | **GCI (save) files**     |

Bolded items support both reading and writing. Others are read-only.

[1]: https://github.com/sopoforic/cgrr-archery
[2]: https://github.com/sopoforic/cgrr-dangerousdave
[3]: https://github.com/sopoforic/cgrr-kobodeluxe
[4]: https://github.com/sopoforic/cgrr-mariospicross
[5]: https://github.com/sopoforic/cgrr-megapede
[6]: https://github.com/sopoforic/cgrr-gameboy
[7]: https://github.com/sopoforic/cgrr-gamecube