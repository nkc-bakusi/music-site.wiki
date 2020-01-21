```
-- phpMyAdmin SQL Dump
-- version 4.8.5
-- https://www.phpmyadmin.net/
--
-- Host: 127.0.0.1
-- Generation Time: 
-- サーバのバージョン： 10.1.38-MariaDB
-- PHP Version: 7.3.4

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `music_site`
--

-- --------------------------------------------------------

--
-- テーブルの構造 `music`
--

CREATE TABLE `music` (
  `id` int(10) NOT NULL,
  `song_name` varchar(30) CHARACTER SET utf8 COLLATE utf8_bin NOT NULL,
  `bpm` int(11) NOT NULL,
  `artist_name` varchar(30) CHARACTER SET utf8 NOT NULL,
  `play_time` time NOT NULL,
  `mp3data` varchar(255) NOT NULL DEFAULT 'sample_music.mp3'
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- テーブルのデータのダンプ `music`
--

INSERT INTO `music` (`id`, `song_name`, `bpm`, `artist_name`, `play_time`, `mp3data`) VALUES
(1, '勇気100%', 140, '光GENJI', '04:10:00', 'sample_music.mp3'),
(2, '紅', 157, 'XJAPAN', '05:52:00', 'sample_music.mp3'),
(3, 'マリーゴールド', 106, 'あいみょん', '05:08:00', 'sample_music.mp3'),
(4, '紅蓮華', 135, 'LiSA', '03:58:00', 'sample_music.mp3'),
(5, '馬と鹿', 91, '米津玄師', '04:28:00', 'sample_music.mp3'),
(6, '公然の秘密', 165, '椎名林檎', '03:01:00', 'sample_music.mp3'),
(7, 'Happiness', 116, '嵐', '04:18:00', 'sample_music.mp3'),
(8, '粉雪', 82, 'レミオロメン', '05:25:00', 'sample_music.mp3'),
(9, 'フレア', 108, 'Superfly', '04:12:00', 'sample_music.mp3'),
(10, 'パプリカ', 102, 'Foorin', '03:28:00', 'sample_music.mp3'),
(11, '#302', 79, '平井堅', '04:28:00', 'sample_music.mp3'),
(12, 'test_song', 100, 'test_artist', '10:00:00', 'sample_music.mp3');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `music`
--
ALTER TABLE `music`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `music`
--
ALTER TABLE `music`
  MODIFY `id` int(10) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=13;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;

```