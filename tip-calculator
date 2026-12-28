import 'package:flutter/material.dart';

void main() => runApp(const TipApp());

class TipApp extends StatelessWidget {
  const TipApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.deepOrange),
      home: const TipPage(),
    );
  }
}

class TipPage extends StatefulWidget {
  const TipPage({super.key});

  @override
  State<TipPage> createState() => _TipPageState();
}

class _TipPageState extends State<TipPage> {
  double bill = 0;
  int tipPercent = 10;
  int people = 1;
  String? billError;

  // Calculated from state, so they can never go out of sync.
  double get tip => bill * tipPercent / 100;
  double get total => bill + tip;
  double get tipPerPerson => tip / people;
  double get totalPerPerson => total / people;

  void updateBill(String input) {
    final text = input.replaceAll(',', '').trim(); // accepts 1,000
    final value = double.tryParse(text);
    // tryParse also accepts -5, NaN and Infinity, so reject those.
    final valid = value != null && value.isFinite && value >= 0;

    setState(() {
      bill = valid ? value : 0;
      billError = text.isEmpty || valid ? null : 'Enter a valid amount';
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Tip Calculator')),
      body: SafeArea(
        child: Center(
          // Scrolls when the keyboard or a short screen takes up space.
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(16),
            child: ConstrainedBox(
              constraints: const BoxConstraints(maxWidth: 420),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  TextField(
                    keyboardType:
                        const TextInputType.numberWithOptions(decimal: true),
                    maxLength: 12,
                    decoration: InputDecoration(
                      labelText: 'Bill amount',
                      prefixText: '₹ ',
                      counterText: '',
                      errorText: billError,
                      border: const OutlineInputBorder(),
                    ),
                    onChanged: updateBill,
                  ),
                  const SizedBox(height: 16),
                  buildControls(),
                  const SizedBox(height: 16),
                  buildResults(),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }

  Widget buildControls() {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('Tip: $tipPercent%'),
            Slider(
              value: tipPercent.toDouble(),
              min: 0,
              max: 30,
              divisions: 30,
              label: '$tipPercent%',
              onChanged: (v) => setState(() => tipPercent = v.round()),
            ),
            Row(
              children: [
                const Expanded(child: Text('People')),
                IconButton(
                  tooltip: 'Remove a person',
                  icon: const Icon(Icons.remove),
                  // null disables the button, so people stays at 1 or more.
                  onPressed:
                      people > 1 ? () => setState(() => people--) : null,
                ),
                Text('$people'),
                IconButton(
                  tooltip: 'Add a person',
                  icon: const Icon(Icons.add),
                  onPressed: () => setState(() => people++),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }

  Widget buildResults() {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            const Text('Total per person'),
            FittedBox(
              fit: BoxFit.scaleDown,
              child: Text(
                '₹ ${totalPerPerson.toStringAsFixed(2)}',
                style:
                    const TextStyle(fontSize: 36, fontWeight: FontWeight.bold),
              ),
            ),
            const Divider(),
            ResultRow(label: 'Tip per person', amount: tipPerPerson),
            ResultRow(label: 'Total tip', amount: tip),
            ResultRow(label: 'Total bill', amount: total),
          ],
        ),
      ),
    );
  }
}

class ResultRow extends StatelessWidget {
  const ResultRow({super.key, required this.label, required this.amount});

  final String label;
  final double amount;

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 4),
      child: Row(
        children: [
          Expanded(child: Text(label)),
          Text('₹ ${amount.toStringAsFixed(2)}'),
        ],
      ),
    );
  }
}
