# ASSIGNMENT_3
import 'package:flutter/material.dart';

void main() {
  runApp(const Assignment3App());
}

// ==========================================
// 1. Model: نموذج البيانات
// ==========================================
class Item {
  final String id;
  final String title;
  final String category;
  final String description;

  Item({
    required this.id,
    required this.title,
    required this.category,
    required this.description,
  });
}

// ==========================================
// 2. Shared State: ChangeNotifier
// ==========================================
class FavoritesModel extends ChangeNotifier {
  final List<Item> _items = [
    Item(
      id: '1',
      title: 'Flutter Book',
      category: 'Books',
      description: 'Complete guide to Flutter architecture and widgets.',
    ),
    Item(
      id: '2',
      title: 'Mechanical Keyboard',
      category: 'Tech',
      description: 'Tactile mechanical keyboard for coding.',
    ),
    Item(
      id: '3',
      title: 'Clean Code',
      category: 'Books',
      description: 'Handbook of agile software craftsmanship.',
    ),
    Item(
      id: '4',
      title: 'Noise Cancelling Headphones',
      category: 'Tech',
      description: 'Wireless headphones with active noise cancellation.',
    ),
  ];

  final Set<String> _favoriteIds = {};

  List<Item> get items => List.unmodifiable(_items);

  List<Item> get favoriteItems =>
      _items.where((item) => _favoriteIds.contains(item.id)).toList();

  int get favoriteCount => _favoriteIds.length;

  bool isFavorite(String id) => _favoriteIds.contains(id);

  void toggleFavorite(String id) {
    if (_favoriteIds.contains(id)) {
      _favoriteIds.remove(id);
    } else {
      _favoriteIds.add(id);
    }
    notifyListeners();
  }

  void deleteItem(String id) {
    _items.removeWhere((item) => item.id == id);
    _favoriteIds.remove(id);
    notifyListeners();
  }
}

final FavoritesModel favoritesModel = FavoritesModel();

// ==========================================
// 3. Root App
// ==========================================
class Assignment3App extends StatelessWidget {
  const Assignment3App({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Assignment 3 - Navigation & State',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
        useMaterial3: true,
      ),
      home: const HomeScreen(),
    );
  }
}

// ==========================================
// 4. Shared Drawer Widget (AppDrawer)
// ==========================================
class AppDrawer extends StatelessWidget {
  const AppDrawer({super.key});

  @override
  Widget build(BuildContext context) {
    return Drawer(
      child: ListView(
        padding: EdgeInsets.zero,
        children: [
          const DrawerHeader(
            decoration: BoxDecoration(color: Colors.indigo),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              mainAxisAlignment: MainAxisAlignment.end,
              children: [
                Icon(Icons.navigation, color: Colors.white, size: 42),
                SizedBox(height: 8),
                Text(
                  'Assignment 3 Menu',
                  style: TextStyle(color: Colors.white, fontSize: 20),
                ),
              ],
            ),
          ),
          ListTile(
            leading: const Icon(Icons.home),
            title: const Text('Home Screen'),
            onTap: () {
              Navigator.pop(context);
              Navigator.pushReplacement(
                context,
                MaterialPageRoute(builder: (_) => const HomeScreen()),
              );
            },
          ),
          ListTile(
            leading: const Icon(Icons.view_module),
            title: const Text('Catalog & Favorites (Tabs)'),
            onTap: () {
              Navigator.pop(context);
              Navigator.pushReplacement(
                context,
                MaterialPageRoute(builder: (_) => const ItemsTabsScreen()),
              );
            },
          ),
          ListTile(
            leading: const Icon(Icons.looks_one),
            title: const Text('Assignment 1 Screen'),
            onTap: () {
              Navigator.pop(context);
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (_) => const LegacyAssignmentScreen(
                    title: 'Assignment 1 Screen',
                  ),
                ),
              );
            },
          ),
          ListTile(
            leading: const Icon(Icons.looks_two),
            title: const Text('Assignment 2 Screen'),
            onTap: () {
              Navigator.pop(context);
              Navigator.push(
                context,
                MaterialPageRoute(
                  builder: (_) => const LegacyAssignmentScreen(
                    title: 'Assignment 2 Screen',
                  ),
                ),
              );
            },
          ),
        ],
      ),
    );
  }
}

// ==========================================
// 5. Home Screen
// ==========================================
class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Home'),
        actions: [
          ListenableBuilder(
            listenable: favoritesModel,
            builder: (context, _) {
              return Padding(
                padding: const EdgeInsets.only(right: 16),
                child: Center(
                  child: Badge(
                    label: Text('${favoritesModel.favoriteCount}'),
                    child: const Icon(Icons.favorite),
                  ),
                ),
              );
            },
          ),
        ],
      ),
      drawer: const AppDrawer(),
      body: Padding(
        padding: const EdgeInsets.all(20),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            const Text(
              'Multi-Screen Navigation & Shared State',
              textAlign: TextAlign.center,
              style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
            ),
            const SizedBox(height: 24),
            FilledButton.icon(
              icon: const Icon(Icons.tab),
              label: const Text('Open Catalog & Favorites (3 Tabs)'),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (_) => const ItemsTabsScreen()),
                );
              },
            ),
            const SizedBox(height: 12),
            OutlinedButton.icon(
              icon: const Icon(Icons.looks_one),
              label: const Text('Go to Assignment 1 Screen'),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (_) => const LegacyAssignmentScreen(
                      title: 'Assignment 1 Screen',
                    ),
                  ),
                );
              },
            ),
            const SizedBox(height: 12),
            OutlinedButton.icon(
              icon: const Icon(Icons.looks_two),
              label: const Text('Go to Assignment 2 Screen'),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(
                    builder: (_) => const LegacyAssignmentScreen(
                      title: 'Assignment 2 Screen',
                    ),
                  ),
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}

// ==========================================
// 6. Tabs Screen (DefaultTabController + TabBar + TabBarView)
// ==========================================
class ItemsTabsScreen extends StatelessWidget {
  const ItemsTabsScreen({super.key});

  Future<void> _openDetail(BuildContext context, Item item) async {
    final bool? shouldDelete = await Navigator.push<bool>(
      context,
      MaterialPageRoute(
        builder: (_) => DetailScreen(item: item),
      ),
    );

    if (shouldDelete == true) {
      favoritesModel.deleteItem(item.id);
      if (context.mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Deleted "${item.title}"')),
        );
      }
    }
  }

  Widget _buildItemList(BuildContext context, List<Item> list) {
    if (list.isEmpty) {
      return const Center(child: Text('No items here yet.'));
    }

    return ListView.builder(
      itemCount: list.length,
      itemBuilder: (context, index) {
        final item = list[index];
        final isFav = favoritesModel.isFavorite(item.id);

        return ListTile(
          title: Text(item.title),
          subtitle: Text(item.category),
          trailing: IconButton(
            icon: Icon(
              isFav ? Icons.favorite : Icons.favorite_border,
              color: isFav ? Colors.red : null,
            ),
            onPressed: () => favoritesModel.toggleFavorite(item.id),
          ),
          onTap: () => _openDetail(context, item),
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return ListenableBuilder(
      listenable: favoritesModel,
      builder: (context, _) {
        final allItems = favoritesModel.items;
        final techItems =
            allItems.where((item) => item.category == 'Tech').toList();
        final favItems = favoritesModel.favoriteItems;

        return DefaultTabController(
          length: 3,
          child: Scaffold(
            appBar: AppBar(
              title: const Text('Catalog'),
              actions: [
                Padding(
                  padding: const EdgeInsets.only(right: 16),
                  child: Center(
                    child: Badge(
                      label: Text('${favoritesModel.favoriteCount}'),
                      child: const Icon(Icons.favorite),
                    ),
                  ),
                ),
              ],
              bottom: const TabBar(
                tabs: [
                  Tab(icon: Icon(Icons.list), text: 'All'),
                  Tab(icon: Icon(Icons.devices), text: 'Tech'),
                  Tab(icon: Icon(Icons.favorite), text: 'Favorites'),
                ],
              ),
            ),
            drawer: const AppDrawer(),
            body: TabBarView(
              children: [
                _buildItemList(context, allItems),
                _buildItemList(context, techItems),
                _buildItemList(context, favItems),
              ],
            ),
          ),
        );
      },
    );
  }
}

// ==========================================
// 7. Detail Screen + AlertDialog Result
// ==========================================
class DetailScreen extends StatelessWidget {
  final Item item;

  const DetailScreen({super.key, required this.item});

  Future<void> _confirmDelete(BuildContext context) async {
    final bool? confirmed = await showDialog<bool>(
      context: context,
      builder: (dialogContext) => AlertDialog(
        title: const Text('Delete this item?'),
        content: Text('Are you sure you want to delete "${item.title}"?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(dialogContext, false),
            child: const Text('Cancel'),
          ),
          FilledButton(
            style: FilledButton.styleFrom(backgroundColor: Colors.red),
            onPressed: () => Navigator.pop(dialogContext, true),
            child: const Text('Delete'),
          ),
        ],
      ),
    );

    if (confirmed == true && context.mounted) {
      Navigator.pop(context, true);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(item.title),
        actions: [
          ListenableBuilder(
            listenable: favoritesModel,
            builder: (context, _) {
              final isFav = favoritesModel.isFavorite(item.id);
              return IconButton(
                icon: Icon(
                  isFav ? Icons.favorite : Icons.favorite_border,
                  color: isFav ? Colors.red : null,
                ),
                onPressed: () => favoritesModel.toggleFavorite(item.id),
              );
            },
          ),
        ],
      ),
      body: Padding(
        padding: const EdgeInsets.all(20),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Chip(label: Text(item.category)),
            const SizedBox(height: 16),
            Text(
              item.description,
              style: const TextStyle(fontSize: 18),
            ),
            const Spacer(),
            SizedBox(
              width: double.infinity,
              child: FilledButton.icon(
                style: FilledButton.styleFrom(backgroundColor: Colors.red),
                icon: const Icon(Icons.delete),
                label: const Text('Delete Item'),
                onPressed: () => _confirmDelete(context),
              ),
            ),
          ],
        ),
      ),
    );
  }
}

// ==========================================
// 8. Placeholder for A1 & A2 Screens
// ==========================================
class LegacyAssignmentScreen extends StatelessWidget {
  final String title;

  const LegacyAssignmentScreen({super.key, required this.title});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(title)),
      drawer: const AppDrawer(),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              'Replace this widget with your $title UI.',
              style: const TextStyle(fontSize: 16),
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: () => Navigator.pop(context),
              child: const Text('Back (Navigator.pop)'),
            ),
          ],
        ),
      ),
    );
  }
}
