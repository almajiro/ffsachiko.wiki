```
use Almajiro\FFSachiko\FFprobe;
use Almajiro\FFSachiko\FFprobe\Parameters\LogLevel;
use Almajiro\FFSachiko\FFprobe\Parameters\ShowStreams;

use Almajiro\FFSachiko\FFmpeg;
use Almajiro\FFSachiko\FFmpeg\Parameters\Input;
use Almajiro\FFSachiko\FFmpeg\Parameters\Threads;
use Almajiro\FFSachiko\FFmpeg\Parameters\Bitrate;
use Almajiro\FFSachiko\FFmpeg\Parameters\Bitrates\Video as VideoBitrate;
use Almajiro\FFSachiko\FFmpeg\Parameters\Bitrates\Audio as AudioBitrate;
use Almajiro\FFSachiko\FFmpeg\Parameters\Codec;
use Almajiro\FFSachiko\FFmpeg\Parameters\Codecs\Video as VideoCodec;
use Almajiro\FFSachiko\FFmpeg\Parameters\Codecs\Audio as AudioCodec;
use Almajiro\FFSachiko\FFmpeg\Parameters\VideoFilters;
use Almajiro\FFSachiko\FFmpeg\Parameters\VideoFilters\Scale;
use Almajiro\FFSachiko\FFmpeg\Parameters\AudioRate;
use Almajiro\FFSachiko\FFmpeg\Parameters\Crf;
use Almajiro\FFSachiko\FFmpeg\Parameters\TwoPass;
use Almajiro\FFSachiko\FFmpeg\Parameters\Tag;
use Almajiro\FFSachiko\FFmpeg\Parameters\Tags\Video as VideoTag;
use Almajiro\FFSachiko\FFmpeg\Parameters\Hls\PlaylistType;
use Almajiro\FFSachiko\FFmpeg\Parameters\Hls\SegmentType;
use Almajiro\FFSachiko\FFmpeg\Parameters\Hls\KeyInfoFile;

// Input file
$video ='~/steinsgate.mp4';

// HLS Key Info
$key = 'tools/key_info';

$ffmpeg = new FFmpeg('/usr/local/bin/ffmpeg');
$ffmpeg->setTimeout(3600);

$ffprobe = new FFprobe('/usr/local/bin/ffprobe');

$file = $ffprobe->open($video);
$file->add(new ShowStreams());
$duration = $file->get()['streams'][0]['duration'];

$encoder = $ffmpeg->open(new Input($video));
$encoder->addParameter(new Threads(4));
$encoder->addParameter(new Codec(new VideoCodec('libx264'))); // or libx265
$encoder->addParameter(new Codec(new AudioCodec('libfdk_aac')));
$encoder->addParameter(new Bitrate(new AudioBitrate('192k')));
$encoder->addParameter(new Bitrate(new VideoBitrate('5000k')));
$encoder->addParameter(new AudioRate(48000));

// Comment out this line when convert with H.265
//$encoder->addParameter(new Tag(new VideoTag('hvc1')));

// HLS Parameters
$encoder->addParameter(new PlaylistType('vod'));
$encoder->addParameter(new SegmentType('mpegts'));
$encoder->addParameter(new KeyInfoFile($key));

$videoFilter = new VideoFilters();
$videoFilter->addFilter(new Scale(1280, 720));

$encoder->addParameter($videoFilter);
$encoder->saveAs('output/stream.m3u8')->convertAndProgress(
    function ($frame, $fps, $q, $size, $time, $bitrate, $speed) use ($duration) {
        $times = explode(':', $time);
        $currentTime = $times[2] + $times[1] * 60 + $times[0] * 60 * 60;

        $percentage = (int)$currentTime / (int)$duration;

        echo $currentTime . "/" . $duration . "(" . (int)($percentage * 100) . "%)\n";
    }, true
);

```