import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:media_kit/media_kit.dart';
import 'package:media_kit_video/media_kit_video.dart';
import 'package:file_picker/file_picker.dart';
import 'package:http/http.dart' as http;

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  MediaKit.ensureInitialized();
  runApp(const ImperialPlayerApp());
}

class ImperialPlayerApp extends StatelessWidget {
  const ImperialPlayerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Imperial Player',
      debugShowCheckedModeBanner: false,
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: const Color(0xFF0B1120),
        colorScheme: const ColorScheme.dark(
          primary: Color(0xFF10B981),
          secondary: Color(0xFF06B6D4),
          surface: Color(0xFF111827),
        ),
      ),
      home: const ImperialHomeScreen(),
    );
  }
}

/// SmartComm-inspired interlocking signal-wave logo
class ImperialLogo extends StatelessWidget {
  final double size;
  const ImperialLogo({super.key, this.size = 34});

  @override
  Widget build(BuildContext context) {
    return CustomPaint(size: Size(size, size), painter: _ImperialLogoPainter());
  }
}

class _ImperialLogoPainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final c = Offset(size.width / 2, size.height / 2);
    final r = size.width * 0.44;
    final p1 = Paint()
      ..shader = const LinearGradient(
        colors: [Color(0xFF10B981), Color(0xFF06B6D4), Color(0xFF2563EB)],
      ).createShader(Rect.fromCircle(center: c, radius: r))
      ..style = PaintingStyle.stroke
      ..strokeWidth = size.width * 0.11
      ..strokeCap = StrokeCap.round;

    canvas.drawArc(Rect.fromCircle(center: c, radius: r), -2.2, 4.4, false, p1);
    canvas.drawArc(Rect.fromCircle(center: c, radius: r * 0.62), 0.9, 4.4, false, p1);

    final playPath = Path()
      ..moveTo(c.dx - r * 0.16, c.dy - r * 0.24)
      ..lineTo(c.dx + r * 0.26, c.dy)
      ..lineTo(c.dx - r * 0.16, c.dy + r * 0.24)
      ..close();
    canvas.drawPath(playPath, Paint()..color = const Color(0xFF34D399));
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}

class ImperialHomeScreen extends StatefulWidget {
  const ImperialHomeScreen({super.key});

  @override
  State<ImperialHomeScreen> createState() => _ImperialHomeScreenState();
}

class _ImperialHomeScreenState extends State<ImperialHomeScreen> {
  late final Player player;
  late final VideoController controller;

  int activeSection = 0; // 0 = Video Player, 1 = Translation & Conversion Studio
  String? selectedFilePath;
  String selectedFileName = 'No media loaded';
  String targetLanguage = 'Swahili';
  String targetFormat = 'MP4';
  String engineUrl = 'http://127.0.0.1:8765';
  String statusMessage = 'Ready (100% Free Local Engine)';
  bool isBusy = false;

  final List<String> languages = const [
    'Swahili', 'Arabic', 'English', 'French', 'Spanish', 'Portuguese',
    'Chinese (Mandarin)', 'Hindi', 'German', 'Italian', 'Japanese',
    'Korean', 'Russian', 'Turkish', 'Dutch', 'Polish', 'Vietnamese',
    'Thai', 'Indonesian', 'Amharic', 'Hausa', 'Yoruba', 'Zulu', 'Somali'
  ];

  @override
  void initState() {
    super.initState();
    player = Player();
    controller = VideoController(player);
  }

  @override
  void dispose() {
    player.dispose();
    super.dispose();
  }

  Future<void> pickMediaFile() async {
    final result = await FilePicker.platform.pickFiles(
      type: FileType.custom,
      allowedExtensions: ['mp4', 'mkv', 'mov', 'webm', 'avi', 'mp3', 'wav', 'm4a', 'flac'],
    );
    if (result != null && result.files.single.path != null) {
      final path = result.files.single.path!;
      setState(() {
        selectedFilePath = path;
        selectedFileName = result.files.single.name;
      });
      await player.open(Media(path));
    }
  }

  Future<void> runTranslationJob() async {
    if (selectedFilePath == null) {
      setState(() => statusMessage = 'Please pick a video or audio file first.');
      return;
    }
    setState(() {
      isBusy = true;
      statusMessage = 'Sending to local engine: Transcribing, translating to $targetLanguage & dubbing...';
    });
    try {
      final resp = await http.post(
        Uri.parse('$engineUrl/translate'),
        headers: {'Content-Type': 'application/json'},
        body: jsonEncode({
          'file_path': selectedFilePath,
          'target_language': targetLanguage,
          'output_format': targetFormat.toLowerCase(),
        }),
      );
      if (resp.statusCode == 200) {
        final data = jsonDecode(resp.body);
        final outPath = data['output_path'] as String;
        setState(() {
          statusMessage = 'Done! Saved to: $outPath';
          activeSection = 0;
        });
        await player.open(Media(outPath));
      } else {
        setState(() => statusMessage = 'Engine error (${resp.statusCode}): ${resp.body}');
      }
    } catch (e) {
      setState(() => statusMessage = 'Cannot reach local engine at $engineUrl. Start engine/translate_engine.py on Windows.');
    } finally {
      setState(() => isBusy = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: const Color(0xFF111827),
        title: const Row(
          children: [
            ImperialLogo(size: 30),
            SizedBox(width: 10),
            Text('Imperial Player', style: TextStyle(fontWeight: FontWeight.bold)),
          ],
        ),
        actions: [
          TextButton.icon(
            onPressed: pickMediaFile,
            icon: const Icon(Icons.folder_open, color: Color(0xFF34D399)),
            label: const Text('Open Media', style: TextStyle(color: Color(0xFF34D399))),
          ),
          const SizedBox(width: 8),
        ],
      ),
      drawer: Drawer(
        backgroundColor: const Color(0xFF0F172A),
        child: ListView(
          padding: EdgeInsets.zero,
          children: [
            const DrawerHeader(
              decoration: BoxDecoration(color: Color(0xFF111827)),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                mainAxisAlignment: MainAxisAlignment.end,
                children: [
                  ImperialLogo(size: 46),
                  SizedBox(height: 10),
                  Text('Imperial Player', style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
                  Text('100% Free Local Media & Translation', style: TextStyle(fontSize: 12, color: Colors.white60)),
                ],
              ),
            ),
            ListTile(
              leading: const Icon(Icons.play_circle_fill, color: Color(0xFF10B981)),
              title: const Text('Video Player'),
              selected: activeSection == 0,
              onTap: () {
                setState(() => activeSection = 0);
                Navigator.pop(context);
              },
            ),
            ListTile(
              leading: const Icon(Icons.translate, color: Color(0xFF06B6D4)),
              title: const Text('Translation & Conversion Studio'),
              selected: activeSection == 1,
              onTap: () {
                setState(() => activeSection = 1);
                Navigator.pop(context);
              },
            ),
          ],
        ),
      ),
      body: activeSection == 0 ? _buildPlayerView() : _buildStudioView(),
    );
  }

  Widget _buildPlayerView() {
    return Column(
      children: [
        Expanded(
          child: Container(
            color: Colors.black,
            child: Video(controller: controller),
          ),
        ),
        Container(
          padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
          color: const Color(0xFF111827),
          child: Row(
            children: [
              Expanded(
                child: Text(
                  selectedFileName,
                  overflow: TextOverflow.ellipsis,
                  style: const TextStyle(fontWeight: FontWeight.w600),
                ),
              ),
              ElevatedButton.icon(
                onPressed: () => setState(() => activeSection = 1),
                icon: const Icon(Icons.translate),
                label: const Text('Translate This Video'),
              ),
            ],
          ),
        ),
      ],
    );
  }

  Widget _buildStudioView() {
    return SingleChildScrollView(
      padding: const EdgeInsets.all(20),
      child: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 720),
          child: Card(
            color: const Color(0xFF111827),
            shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(14)),
            child: Padding(
              padding: const EdgeInsets.all(20),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  const Text(
                    'Universal Video Translator & Converter',
                    style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
                  ),
                  const SizedBox(height: 6),
                  const Text(
                    'Works on uncaptioned word-of-mouth videos and audio files of any size.',
                    style: TextStyle(color: Colors.white70),
                  ),
                  const SizedBox(height: 18),
                  ListTile(
                    tileColor: const Color(0xFF0F172A),
                    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10)),
                    leading: const Icon(Icons.movie, color: Color(0xFF10B981)),
                    title: Text(selectedFileName),
                    trailing: TextButton(onPressed: pickMediaFile, child: const Text('Browse')),
                  ),
                  const SizedBox(height: 16),
                  DropdownButtonFormField<String>(
                    value: targetLanguage,
                    decoration: const InputDecoration(labelText: 'Target Language (Audio Dub + Captions)', border: OutlineInputBorder()),
                    items: languages.map((l) => DropdownMenuItem(value: l, child: Text(l))).toList(),
                    onChanged: (v) => setState(() => targetLanguage = v ?? 'Swahili'),
                  ),
                  const SizedBox(height: 14),
                  DropdownButtonFormField<String>(
                    value: targetFormat,
                    decoration: const InputDecoration(labelText: 'Output Format', border: OutlineInputBorder()),
                    items: const ['MP4', 'MKV', 'MOV', 'WEBM'].map((f) => DropdownMenuItem(value: f, child: Text(f))).toList(),
                    onChanged: (v) => setState(() => targetFormat = v ?? 'MP4'),
                  ),
                  const SizedBox(height: 14),
                  TextFormField(
                    initialValue: engineUrl,
                    decoration: const InputDecoration(
                      labelText: 'Local Windows Engine URL (or PC Wi-Fi IP for Android)',
                      border: OutlineInputBorder(),
                    ),
                    onChanged: (v) => engineUrl = v.trim(),
                  ),
                  const SizedBox(height: 20),
                  ElevatedButton.icon(
                    onPressed: isBusy ? null : runTranslationJob,
                    style: ElevatedButton.styleFrom(
                      backgroundColor: const Color(0xFF10B981),
                      foregroundColor: Colors.black,
                      padding: const EdgeInsets.symmetric(vertical: 14),
                    ),
                    icon: isBusy
                        ? const SizedBox(width: 18, height: 18, child: CircularProgressIndicator(strokeWidth: 2))
                        : const Icon(Icons.auto_awesome),
                    label: Text(isBusy ? 'Processing...' : 'Translate, Dub & Burn Captions ($targetLanguage)'),
                  ),
                  const SizedBox(height: 14),
                  Text(statusMessage, style: const TextStyle(color: Color(0xFF34D399))),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}