try to add this in it 

import 'dart:async';
import 'dart:math' as math;
import 'dart:ui';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

// ---------------------------------------------------------------------------
// 1. DATA MODEL
// ---------------------------------------------------------------------------
class Project {
final String id;
final String title;
final String type;
final String description;
final String reason;
final List<String> features;
final Color spineColor;

Project({
required this.id,
required this.title,
required this.type,
required this.description,
required this.reason,
required this.features,
required this.spineColor,
});
}

final List<Project> projects = [
Project(
id: 'p1',
title: 'NEXUS CORE',
type: 'System Arch',
description: 'A scalable microservices aggregator tailored for high-frequency data ingestion.',
reason: 'To solve the bottleneck in legacy data pipelines.',
features: ['Node.js', 'Kafka', 'Redis', 'Docker'],
spineColor: const Color(0xFF212121),
),
Project(
id: 'p2',
title: 'AETHER UI',
type: 'Library',
description: 'React-based component library focusing on accessibility and dark-mode.',
reason: 'Unified UI consistency across internal products.',
features: ['React', 'TypeScript', 'Storybook'],
spineColor: const Color(0xFF2C2C2C),
),
Project(
id: 'p3',
title: 'PROJECT ZERO',
type: 'Security',
description: 'Penetration testing dashboard visualizing network vulnerabilities in 3D.',
reason: 'Exploration of WebGL for cybersecurity data.',
features: ['Three.js', 'Python', 'WebSockets'],
spineColor: const Color(0xFF1a1a1a),
),
Project(
id: 'p4',
title: 'CHRONOS',
type: 'SaaS',
description: 'Time-tracking API that integrates with Jira to predict sprint slippage.',
reason: 'Better resource planning for agile teams.',
features: ['Python', 'TensorFlow', 'FastAPI'],
spineColor: const Color(0xFF263238),
),
Project(
id: 'p5',
title: 'VORTEX ENG',
type: 'Game Dev',
description: 'Custom 2D physics engine built from scratch in C++ and WebAssembly.',
reason: 'Deep dive into memory management.',
features: ['C++', 'WASM', 'WebGL'],
spineColor: const Color(0xFF3E2723),
),
];

// ---------------------------------------------------------------------------
// 2. MAIN APP SETUP
// ---------------------------------------------------------------------------
void main() {
runApp(const PortfolioApp());
}

class PortfolioApp extends StatelessWidget {
const PortfolioApp({super.key});

@override
Widget build(BuildContext context) {
return MaterialApp(
title: 'The Archive',
debugShowCheckedModeBanner: false,
theme: ThemeData(
brightness: Brightness.dark,
scaffoldBackgroundColor: const Color(0xFF050505),
primaryColor: const Color(0xFFFF8C00), // Orange
fontFamily: 'Courier', // Monospace feel
useMaterial3: true,
),
home: const PortfolioHome(),
);
}
}

// ---------------------------------------------------------------------------
// 3. MAIN SCREEN (SHELF + PANEL)
// ---------------------------------------------------------------------------
class PortfolioHome extends StatefulWidget {
const PortfolioHome({super.key});

@override
State<PortfolioHome> createState() => _PortfolioHomeState();
}

class _PortfolioHomeState extends State<PortfolioHome> {
Project? _selectedProject;
bool _isPanelOpen = false;

void _openProject(Project project) {
setState(() {
_selectedProject = project;
_isPanelOpen = true;
});
}

void _closePanel() {
setState(() {
_isPanelOpen = false;
});
}

@override
Widget build(BuildContext context) {
return Scaffold(
body: Stack(
children: [
// A. The Bookshelf Layer
Positioned.fill(
child: BookshelfView(
onBookTap: _openProject,
),
),

          // B. The Header Layer (Pointer events pass through)
          const Positioned(
            top: 40,
            left: 0,
            right: 0,
            child: IgnorePointer(
              child: HeaderWidget(),
            ),
          ),

          // C. The Detail Panel Layer (Animated Slide-in)
          AnimatedPositioned(
            duration: const Duration(milliseconds: 500),
            curve: Curves.easeOutQuart,
            top: 0,
            bottom: 0,
            left: _isPanelOpen ? 0 : -500, // Slide from left
            width: math.min(500, MediaQuery.of(context).size.width * 0.9),
            child: ProjectDetailPanel(
              project: _selectedProject,
              onClose: _closePanel,
            ),
          ),

          // D. Backdrop (Click outside to close)
          if (_isPanelOpen)
            Positioned.fill(
              left: math.min(500, MediaQuery.of(context).size.width * 0.9),
              child: GestureDetector(
                onTap: _closePanel,
                child: Container(color: Colors.black.withOpacity(0.01)),
              ),
            ),
        ],
      ),
    );
}
}

// ---------------------------------------------------------------------------
// 4. THE BOOKSHELF WIDGET (SCROLL & ANIMATION)
// ---------------------------------------------------------------------------
class BookshelfView extends StatefulWidget {
final Function(Project) onBookTap;

const BookshelfView({super.key, required this.onBookTap});

@override
State<BookshelfView> createState() => _BookshelfViewState();
}

class _BookshelfViewState extends State<BookshelfView> {
late ScrollController _scrollController;
Timer? _autoScrollTimer;
bool _isUserInteracting = false;

// We multiply data to simulate infinite scroll
final int _virtualItemCount = 1000;

@override
void initState() {
super.initState();
// Start in the middle so user can scroll left or right immediately
_scrollController = ScrollController(initialScrollOffset: 10000);

    // Start the auto-scroll loop
    WidgetsBinding.instance.addPostFrameCallback((_) => _startAutoScroll());
}

void _startAutoScroll() {
_autoScrollTimer = Timer.periodic(const Duration(milliseconds: 30), (timer) {
if (!_isUserInteracting && _scrollController.hasClients) {
// Slow drift
_scrollController.jumpTo(_scrollController.offset + 1.5);
}
});
}

@override
void dispose() {
_autoScrollTimer?.cancel();
_scrollController.dispose();
super.dispose();
}

@override
Widget build(BuildContext context) {
return Column(
mainAxisAlignment: MainAxisAlignment.end,
children: [
Expanded(
child: NotificationListener<ScrollNotification>(
onNotification: (notification) {
if (notification is ScrollStartNotification) {
_isUserInteracting = true;
} else if (notification is ScrollEndNotification) {
_isUserInteracting = false;
}
return false;
},
child: ListView.builder(
controller: _scrollController,
scrollDirection: Axis.horizontal,
physics: const BouncingScrollPhysics(),
itemCount: _virtualItemCount,
itemBuilder: (context, index) {
// Modulo to loop through projects array
final project = projects[index % projects.length];
return Padding(
padding: const EdgeInsets.symmetric(horizontal: 2.0),
child: Align(
alignment: Alignment.bottomCenter,
child: BookWidget(
project: project,
onTap: () => widget.onBookTap(project),
),
),
);
},
),
),
),
// The Wooden Plank
Container(
height: 40,
width: double.infinity,
decoration: BoxDecoration(
gradient: LinearGradient(
colors: [
const Color(0xFF3E2723),
const Color(0xFF5D4037),
const Color(0xFF3E2723),
],
stops: const [0.0, 0.5, 1.0],
begin: Alignment.topCenter,
end: Alignment.bottomCenter,
),
boxShadow: [
BoxShadow(color: Colors.black, offset: Offset(0, -5), blurRadius: 10)
]
),
),
],
);
}
}

// ---------------------------------------------------------------------------
// 5. THE INTERACTIVE BOOK
// ---------------------------------------------------------------------------
class BookWidget extends StatefulWidget {
final Project project;
final VoidCallback onTap;

const BookWidget({
super.key,
required this.project,
required this.onTap,
});

@override
State<BookWidget> createState() => _BookWidgetState();
}

class _BookWidgetState extends State<BookWidget> with SingleTickerProviderStateMixin {
bool _isHovered = false;

// Random rotation for natural feel
late double _randomRotation;

@override
void initState() {
super.initState();
_randomRotation = (math.Random().nextDouble() * 0.04) - 0.02; // Small +/- rotation
}

@override
Widget build(BuildContext context) {
// Responsive sizing
final isMobile = MediaQuery.of(context).size.width < 600;
final width = isMobile ? 50.0 : 60.0;
final height = isMobile ? 260.0 : 320.0;

    return MouseRegion(
      onEnter: (_) => setState(() => _isHovered = true),
      onExit: (_) => setState(() => _isHovered = false),
      cursor: SystemMouseCursors.click,
      child: GestureDetector(
        onTap: widget.onTap,
        child: AnimatedContainer(
          duration: const Duration(milliseconds: 300),
          curve: Curves.easeOutBack,
          width: width,
          height: height,
          // THE 3D "PULL" EFFECT
          transform: _isHovered
              ? (Matrix4.identity()..translate(0.0, -30.0, 0.0)..scale(1.1)) // Pull up & Scale
              : (Matrix4.identity()..rotateZ(_randomRotation)), // Resting state
          margin: EdgeInsets.only(bottom: _isHovered ? 20 : 0), // Lift visual
          decoration: BoxDecoration(
            color: widget.project.spineColor,
            borderRadius: BorderRadius.circular(3),
            boxShadow: _isHovered
                ? [
              BoxShadow(color: const Color(0xFFFF8C00).withOpacity(0.4), blurRadius: 20, spreadRadius: 2),
              BoxShadow(color: Colors.black.withOpacity(0.8), offset: const Offset(10, 20), blurRadius: 15),
            ]
                : [
              BoxShadow(color: Colors.black.withOpacity(0.5), offset: const Offset(5, 0), blurRadius: 5),
            ],
            border: Border.all(
              color: _isHovered ? const Color(0xFFFF8C00) : Colors.white10,
              width: 1,
            ),
          ),
          child: Stack(
            children: [
              // Spine Texture Gradient
              Container(
                decoration: BoxDecoration(
                  gradient: LinearGradient(
                    colors: [Colors.white.withOpacity(0.05), Colors.transparent, Colors.black.withOpacity(0.3)],
                    begin: Alignment.centerLeft,
                    end: Alignment.centerRight,
                  ),
                ),
              ),
              // Spine Content
              Center(
                child: RotatedBox(
                  quarterTurns: 3, // Vertical text bottom-to-top
                  child: Column(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      Text(
                        widget.project.title,
                        style: TextStyle(
                          color: _isHovered ? const Color(0xFFFF8C00) : Colors.grey[400],
                          fontWeight: FontWeight.bold,
                          fontSize: 14,
                          letterSpacing: 1.5,
                        ),
                      ),
                      const SizedBox(width: 15),
                      // Mini Logo Indicator
                      Container(
                        margin: const EdgeInsets.only(top: 10),
                        width: 12,
                        height: 12,
                        decoration: BoxDecoration(
                          shape: BoxShape.circle,
                          color: const Color(0xFFFF8C00).withOpacity(_isHovered ? 1.0 : 0.5),
                        ),
                      )
                    ],
                  ),
                ),
              ),
            ],
          ),
        ),
      ),
    );
}
}

// ---------------------------------------------------------------------------
// 6. THE HEADER
// ---------------------------------------------------------------------------
class HeaderWidget extends StatelessWidget {
const HeaderWidget({super.key});

@override
Widget build(BuildContext context) {
return Column(
children: [
Text(
"THE ARCHIVE",
style: TextStyle(
fontSize: 32,
fontWeight: FontWeight.bold,
letterSpacing: 4,
color: const Color(0xFFFF8C00),
shadows: [
BoxShadow(color: const Color(0xFFFF8C00).withOpacity(0.5), blurRadius: 15)
],
),
),
const SizedBox(height: 8),
const Text(
"Select a tome to view project details",
style: TextStyle(color: Colors.grey, fontSize: 12),
),
],
);
}
}

// ---------------------------------------------------------------------------
// 7. THE DETAIL SIDE PANEL
// ---------------------------------------------------------------------------
class ProjectDetailPanel extends StatelessWidget {
final Project? project;
final VoidCallback onClose;

const ProjectDetailPanel({super.key, this.project, required this.onClose});

@override
Widget build(BuildContext context) {
if (project == null) return const SizedBox();

    return Container(
      decoration: BoxDecoration(
        color: const Color(0xFF0F0F0F),
        border: const Border(right: BorderSide(color: Color(0xFFFF8C00), width: 2)),
        boxShadow: [
          BoxShadow(color: Colors.black.withOpacity(0.8), blurRadius: 50, spreadRadius: 10)
        ],
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          // Close Button
          Align(
            alignment: Alignment.topRight,
            child: IconButton(
              icon: const Icon(Icons.close, color: Colors.grey),
              onPressed: onClose,
              padding: const EdgeInsets.all(20),
            ),
          ),

          Expanded(
            child: ListView(
              padding: const EdgeInsets.symmetric(horizontal: 30),
              children: [
                // Header
                Container(
                  padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                  decoration: BoxDecoration(
                      color: const Color(0xFFFF8C00),
                      borderRadius: BorderRadius.circular(4)
                  ),
                  child: Text(
                    project!.type,
                    style: const TextStyle(color: Colors.black, fontWeight: FontWeight.bold, fontSize: 12),
                  ),
                ),
                const SizedBox(height: 15),
                Text(
                  project!.title,
                  style: const TextStyle(fontSize: 36, fontWeight: FontWeight.bold, color: Colors.white),
                ),
                const SizedBox(height: 30),

                // Meta Sections
                _buildSectionTitle("PURPOSE"),
                Text(project!.reason, style: const TextStyle(color: Colors.white70, height: 1.5)),
                const SizedBox(height: 25),

                _buildSectionTitle("DESCRIPTION"),
                Text(project!.description, style: const TextStyle(color: Colors.white70, height: 1.5)),
                const SizedBox(height: 25),

                _buildSectionTitle("TECH STACK"),
                Wrap(
                  spacing: 10,
                  runSpacing: 10,
                  children: project!.features.map((f) => Chip(
                    label: Text(f),
                    backgroundColor: const Color(0xFF222222),
                    labelStyle: const TextStyle(color: Colors.grey),
                    side: BorderSide.none,
                  )).toList(),
                ),

                const SizedBox(height: 50),

                // Actions
                ElevatedButton(
                  onPressed: () {},
                  style: ElevatedButton.styleFrom(
                    backgroundColor: const Color(0xFFFF8C00),
                    foregroundColor: Colors.black,
                    padding: const EdgeInsets.symmetric(vertical: 20),
                    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(2)),
                  ),
                  child: const Text("VIEW PROJECT", style: TextStyle(fontWeight: FontWeight.bold, letterSpacing: 1.2)),
                ),
                const SizedBox(height: 15),
                OutlinedButton(
                  onPressed: () {},
                  style: OutlinedButton.styleFrom(
                    side: const BorderSide(color: Colors.grey),
                    foregroundColor: Colors.white,
                    padding: const EdgeInsets.symmetric(vertical: 20),
                    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(2)),
                  ),
                  child: const Text("CONTACT DEVELOPER"),
                ),
                const SizedBox(height: 50),
              ],
            ),
          ),
        ],
      ),
    );
}

Widget _buildSectionTitle(String title) {
return Padding(
padding: const EdgeInsets.only(bottom: 10),
child: Text(
title,
style: const TextStyle(color: Color(0xFFFF8C00), fontSize: 12, letterSpacing: 1.5, fontWeight: FontWeight.bold),
),
);
}
}
