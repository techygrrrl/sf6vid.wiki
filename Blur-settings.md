<img width="1530" alt="Screen Shot 2023-09-16 at 2 46 49 AM" src="https://github.com/techygrrrl/sf6vid/assets/88961088/e89956ec-3707-44af-8666-8d667779bdf0">

The blur settings can be configured to use one of the following options:

| Blur type | How to use   | Description                                                                                                                                                                                                             |
| --------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| pixelize  | (default)    | Pixelize is a new ffmpeg 6+ filter and is the default. It provides better censoring and looks cooler with the blocky look.                                                                                              |
| box blur  | `--box-blur` | Box blur is an existing filter. Use this if you are using a version of ffmpeg older than 6. Optionally adjust the `--blur 6` value to a higher number to increase blur, or a lower number if there is an unknown error. |

In the screenshot below, box blur (original, more version support) is the top one, and pixelize (new, default) is the bottom one.


## Pixelize (default)

<img width="1392" alt="screenshot-pixelize" src="https://github.com/techygrrrl/sf6vid/assets/88961088/6ede648f-2009-446d-a220-7a63a24c6c6a">


### Quality concerns with the new pixelize filter on Ubuntu

The different blur types have been tested on macOS, Windows and Ubuntu WSL on Windows. In ffmpeg 6 on WSL, the quality of the new ffmpeg 6+ pixelize filter causes the whole video to be slightly pixelized (this appears to be a bug), while on macOS and Windows, only the censored areas are pixelized (as expected).

For this reason, it's recommended to use sf6vid on either macOS or Windows when using the default configuration, otherwise use the `--box-blur` filter to use the original box blur effect.


## Box blur

<img width="1392" alt="screenshot-boxblur" src="https://github.com/techygrrrl/sf6vid/assets/88961088/61490f22-59be-473a-83cc-4e20ace410ef">
