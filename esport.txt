import 'package:flutter/material.dart';

void main() {
  runApp(const EsportsApp());
}

class EsportsApp extends StatelessWidget {
  const EsportsApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'India Free Fire Esports',
      theme: ThemeData.dark().copyWith(
        scaffoldBackgroundColor: const Color(0xFF101014),
        primaryColor: Colors.deepOrange,
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int selectedIndex = 0;

  final pages = const [
    Center(child: Text('INDIA FREE FIRE ESPORTS')),
    Center(child: Text('Find Team')),
    Center(child: Text('Find Player')),
    Center(child: Text('Tournaments')),
    Center(child: Text('My Profile')),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text(
          'INDIA FREE FIRE ESPORTS',
          style: TextStyle(
            color: Colors.deepOrange,
            fontWeight: FontWeight.bold,
          ),
        ),
        backgroundColor: const Color(0xFF191919),
      ),
      body: pages[selectedIndex],
      bottomNavigationBar: NavigationBar(
        backgroundColor: const Color(0xFF191919),
        selectedIndex: selectedIndex,
        onDestinationSelected: (index) {
          setState(() => selectedIndex = index);
        },
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          NavigationDestination(
            icon: Icon(Icons.groups),
            label: 'Find Team',
          ),
          NavigationDestination(
            icon: Icon(Icons.person_search),
            label: 'Find Player',
          ),
          NavigationDestination(
            icon: Icon(Icons.emoji_events),
            label: 'Tournament',
          ),
          NavigationDestination(
            icon: Icon(Icons.person),
            label: 'Profile',
          ),
        ],
      ),
    );
  }
}
