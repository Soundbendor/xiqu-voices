# Xiqu Voices

**A Chinese opera audio and lyrics corpus** from the [Soundbendor Lab](https://www.soundbendor.org).

Sung excerpts (arias, 唱段) from Chinese opera, with song-level metadata, lyrics in the original Chinese, a modern Mandarin
rendering, toneless pinyin and an English translation, plus emotion tags and a song-level sentiment label.

| | |
|---|---|
| Songs | 52 |
| Recordings | 119 (4.0 hours), 20 singers |
| Genres | jingju (Peking opera) 45, kunqu 4, yuju (Henan opera) 3 |
| Role types | dan (female roles) 29, sheng (male roles) 23 |
| Delivery | 79 a cappella, 40 accompanied |
| Audio | WAV, mostly 44.1 kHz 16- or 24-bit, 4 files at 96 kHz, as received from the sources |

## Getting the data
The **audio is two zip files** (about 1.4 GB in all), attached to the [v1.3 release](https://github.com/Soundbendor/xiqu-voices/releases/tag/v1.3), not stored in the repository files:
- [xiqu-voices-v1.3-audio-part1.zip](https://github.com/Soundbendor/xiqu-voices/releases/download/v1.3/xiqu-voices-v1.3-audio-part1.zip) (704 MiB)
- [xiqu-voices-v1.3-audio-part2.zip](https://github.com/Soundbendor/xiqu-voices/releases/download/v1.3/xiqu-voices-v1.3-audio-part2.zip) (680 MiB)

Unzip both into the same folder to get `audio/<song_id>/wavNN.wav`. The metadata, lyrics and translations are in this repository (`data/`).

```
data/songs.csv          one row per song: titles, first line, genre, role type, emotion tags, sentiment
data/recordings.csv     one row per recording: file, source dataset, singer, accompaniment, sample rate, duration
data/lyrics.csv         lyrics per song: original, modern Mandarin, English, pinyin
data/metadata/<id>.yaml the same information per song, with every recording
audio/<id>/wavNN.wav    recordings (from the release zips)
```
A recording is identified by **song_id + take**, for example `10/wav00`, because take names repeat across songs. The `file`
column in `recordings.csv` is `ch/<song_id>/wavNN.wav`: read it as `audio/<song_id>/wavNN.wav` in the release zips.

## Fields
In the CSV files nested fields are flattened with underscores, for example `play_zh`, `play_pinyin`, `play_en`, `first_line_en`, `qupai_zh`, `aria_title_zh`. The YAML files keep them nested.

**Songs** (`songs.csv`, `lyrics.csv`, and `data/metadata/<id>.yaml`)

| Field | Meaning | Example |
|---|---|---|
| `song_id` | Song number. Not consecutive: songs were drawn from larger source collections | `10` |
| `play` | The opera the aria comes from (剧目), in `zh`, `pinyin` and `en` | 空城计, *The stratagem of the empty city* |
| `first_line` | Opening lyric line, in `zh`, `pinyin` and `en`. Conventionally identifies an aria | 我正在城楼观山景 |
| `qupai` | Kunqu only: name of the tune pattern (曲牌) | 端正好 |
| `aria_title` | The aria's own name, when it has one | |
| `genre` | Opera form: `jingju` (Peking opera), `kunqu`, `yuju` (Henan opera) | `jingju` |
| `role_type` | Role type (行当): `dan` (female roles) or `sheng` (male roles) | `sheng` |
| `emotion_tags` | Free-text emotion words, separated by `;` in the CSV | `confident;composed` |
| `sentiment` | Song-level label: `positive` or `negative`. `sentiment_binary` is the same label as 1 or 0 | `positive` |
| `lyrics` | `zh` original text, `zh_modern` modern Mandarin, `en` English, `pinyin` toneless pinyin (`/` = phrase break) | |
| `n_recordings` | Number of recordings of the song | `7` |
| `note` | Curator's note, for a few songs (lyric source, singer relabeling, known issues) | |
| `song_dir` | Folder of the song in the release zips, as `ch/<song_id>/` (read as `audio/<song_id>/`) | `ch/10/` |

**Recordings** (`recordings.csv`, and the `recordings` block of each YAML)

| Field | Meaning | Example |
|---|---|---|
| `recording_id` | `song_id/take`. Take names repeat across songs, so always use both | `10/wav00` |
| `file` | Path in the release zips: `ch/<song_id>/wavNN.wav` is `audio/<song_id>/wavNN.wav` | `ch/10/wav00.wav` |
| `source_dataset` | Where the audio comes from: `svad` or `jingju_a_cappella` | `svad` |
| `accompaniment` | `a_cappella` or `accompanied` | `accompanied` |
| `cross_gender_role` | Singer's gender differs from the role type (a male dan or a female sheng) | `false` |
| `sample_rate`, `channels`, `bit_depth` | Read from the WAV file itself | 44100, 1, 16 |
| `duration_s` | Length of the file in seconds | `188.83` |
| `duration_s_source` | Length given by the source dataset, before silence was trimmed | `190.41` |
| `yaml_matches_file` | `True` if the WAV header agrees with the metadata. One file does not (see below) | `True` |
| `source_metadata_mismatch` | Set when the source dataset's own metadata disagreed with the file | |
| `singer_id`, `singer_gender`, `singer_level` | Anonymized singer ID, `male` or `female`, and `professional`, `amateur` or `mixed` | `mal_12`, `male`, `professional` |

## Please read before using
- **Translations are machine-generated and not yet reviewed by a human.** This applies to the English text and the modern
  Mandarin rendering. Treat them as aids, not as reference translations. Pinyin is automatic and toneless.
- **Singer level** (`professional`, `amateur`, `mixed`) is inferred from the source metadata and not confirmed.
- **Sentiment and emotion tags** are annotations made for research. Report problems as issues.
- Some recordings have leading or trailing silence trimmed, so `duration_s` is often shorter than `duration_s_source`.
- Audio is kept in its mixed source formats. One file, `10/wav06`, has a header that differs from its source metadata
  (see `audio.source_metadata_mismatch` in its YAML).
- Song IDs are not consecutive because the songs were drawn from larger source collections.

## Sources and license
The recordings come from two public datasets and keep their own terms:
- **Singing Voice Audio Dataset** (C4DM, Queen Mary University of London; Black, Li and Tian, ICMPC 2014), Chinese opera portion:
  105 recordings (`source_dataset: svad`), CC BY-NC-SA. See <http://isophonics.org/SingingVoiceDataset>.
- **Jingju a cappella Singing Dataset, part 1** (MTG-UPF / CompMusic; Gong et al.): 14 recordings
  (`source_dataset: jingju_a_cappella`), CC BY-NC 4.0, from [Zenodo 1323561](https://zenodo.org/records/1323561).

The compilation, the metadata, the lyrics renderings, the translations and the annotations are released under
**[CC BY-NC-SA 4.0](LICENSE)**. Non-commercial use only. The original Chinese lyric texts are traditional works.
If you redistribute any audio, keep its source attribution and terms.

## Citation
If you use Xiqu Voices, please cite this dataset and the work it grew out of, and also cite the two source datasets above.

> Wang, S. (2025). *Comparative Analysis of Sentiment in Chinese Opera with Different Features.* Research project in
> lieu of thesis, M.S. in Computer Science, Oregon State University.
> [PDF](https://www.soundbendor.org/assets/pdf/theses/wang2025comparative.pdf)

See `CITATION.cff`.

## Contact
Soundbendor Lab, <https://www.soundbendor.org>. Open an issue in this repository.
