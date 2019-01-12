If you want some progress during convert. you can use `convertAndProgress()` function.

## Example
```
use Almajiro\FFSachiko\FFprobe;
use Almajiro\FFSachiko\FFprobe\Parameters\LogLevel;
use Almajiro\FFSachiko\FFprobe\Parameters\ShowStreams;

use Almajiro\FFSachiko\FFmpeg;
use Almajiro\FFSachiko\FFmpeg\Parameters\Input;
use Almajiro\FFSachiko\FFmpeg\Parameters\Threads;
use Almajiro\FFSachiko\FFmpeg\Parameters\VideoFilters;
use Almajiro\FFSachiko\FFmpeg\Parameters\VideoFilters\Scale;

$video = './air_op.mp4';

$ffmpeg = new FFmpeg('/usr/local/bin/ffmpeg');
$ffprobe = new FFprobe('/usr/local/bin/ffprobe');

$file = $ffprobe->open($video);
$file->add(new ShowStreams());
$duration = $file->get()['streams'][0]['duration'];


$encoder = $ffmpeg->open(new Input($video));
$encoder->addParameter(new Threads(4));
$videoFilter = new VideoFilters();

$videoFilter->addFilter(new Scale(640, 320));

$encoder->addParameter($videoFilter);
$encoder->saveAs('output/video3.mp4')->convertAndProgress(
    function ($frame, $fps, $q, $size, $time, $bitrate, $speed) use ($duration) {
        $times = explode(':', $time);
        $currentTime = $times[2] + $times[1] * 60 + $times[0] * 60 * 60;

        $percentage = (int)$currentTime / (int)$duration;

        echo $currentTime . "/" . $duration . "(" . (int)($percentage * 100) . "%)\n";
    }
);


4.69/202.001800(1%)
8.08/202.001800(3%)
11.19/202.001800(5%)
14.9/202.001800(6%)
18.8/202.001800(8%)
22.75/202.001800(10%)
26.98/202.001800(12%)
.
.
.
.
.
.

189.1/202.001800(93%)
196.48/202.001800(97%)
```