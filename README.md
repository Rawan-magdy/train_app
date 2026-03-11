import 'package:flutter/material.dart';
import 'login_screen.dart';

void main() {
runApp(const MyApp());
}

class MyApp extends StatelessWidget {
const MyApp({super.key});

@override
Widget build(BuildContext context) {
return MaterialApp(
debugShowCheckedModeBanner: false,
title: 'Figma Login UI',
theme: ThemeData(fontFamily: 'Inter'), // Use your preferred font
home: const LoginScreen(),
);
}
} 