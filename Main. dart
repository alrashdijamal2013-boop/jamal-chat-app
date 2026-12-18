import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class Msg {
  String text;
  bool isMe;
  bool seen;
  DateTime time;
  Msg(this.text, this.isMe, {this.seen = false}) : time = DateTime.now();
}

String clock(DateTime t) {
  String m = t.minute.toString().padLeft(2, '0');
  return '${t.hour}:$m';
}

Widget bubble(Msg current) {
  return Align(
    alignment: current.isMe ? Alignment.centerRight : Alignment.centerLeft,
    child: Container(
      margin: EdgeInsets.all(4),
      padding: EdgeInsets.all(10),
      decoration: BoxDecoration(
        color: current.isMe ? Colors.green[200] : Colors.grey[300],
        borderRadius: BorderRadius.circular(12),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.end,
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(current.text),
          Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(clock(current.time), style: TextStyle(fontSize: 11, color: Colors.grey[700])),
              if (current.isMe)
                Icon(
                  current.seen ? Icons.done_all : Icons.done,
                  size: 16,
                  color: current.seen ? Colors.blue : Colors.grey,
                ),
            ],
          ),
        ],
      ),
    ),
  );
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(home: ChatPage());
  }
}

class ChatPage extends StatefulWidget {
  @override
  State<ChatPage> createState() => _ChatPageState();
}

class _ChatPageState extends State<ChatPage> {
  List<Msg> msgs = [
    Msg('هلا واينك ياشيخ', false),
    Msg('بالعمل الان', true, seen: true),
    Msg('جاي لك الان', false),
  ];
  TextEditingController controller = TextEditingController();

  void send() {
    if (controller.text.isEmpty) return;
    Msg m = Msg(controller.text, true);
    setState(() {
      msgs.add(m);
    });
    controller.clear();
    Future.delayed(Duration(seconds: 2), () {
      setState(() {
        m.seen = true;
      });
    });
    Future.delayed(Duration(seconds: 3), () {
      setState(() {
        msgs.add(Msg('تمام، وصلت رسالتك', false));
      });
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('وصلتك رسالة جديدة')),
      );
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('تطبيق جمال')),
      body: Column(
        children: [
          Expanded(
            child: ListView(
              padding: EdgeInsets.all(12),
              children: msgs.map((m) => bubble(m)).toList(),
            ),
          ),
          Row(
            children: [
              Expanded(
                child: TextField(
                  controller: controller,
                  decoration: InputDecoration(hintText: 'اكتب رسالة'),
                ),
              ),
              IconButton(icon: Icon(Icons.send), onPressed: send),
            ],
          ),
        ],
      ),
    );
  }
}
