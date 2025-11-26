import React, { useState } from 'react';
import { View, Text, StyleSheet, FlatList, TouchableOpacity } from 'react-native';
import { useRouter } from 'expo-router';

const dailyTips = [
  "Start your day with a positive thought.",
  "Take deep breaths whenever you feel stressed.",
  "Spend at least 10 minutes on mindfulness.",
  "Drink plenty of water.",
  "Write down 3 things you are grateful for.",
  "Take short breaks during work to refresh your mind.",
  "Avoid overthinking, focus on the present moment.",
  "Listen to calming music to relax your mind.",
  "Spend some time in nature every day.",
  "Read an inspiring book or article.",
  "Practice gentle stretches or yoga for 5 minutes.",
  "Maintain a clean and organized workspace.",
];

export default function DailyTipsScreen() {
  const router = useRouter();
  const [tips] = useState(dailyTips); 

  return (
    <View style={styles.container}>
      <Text style={styles.title}>💡 Daily Tips</Text>

      <FlatList
        data={tips}
        keyExtractor={(_, idx) => idx.toString()}
        contentContainerStyle={{ paddingBottom: 20 }}
        renderItem={({ item }) => (
          <View style={styles.tipCard}>
            <Text style={styles.tipText}>{item}</Text>
          </View>
        )}
      />

      <TouchableOpacity
        style={styles.backButton}
        onPress={() => router.replace('/HomeScreen')}
      >
        <Text style={styles.backText}>Back to Home</Text>
      </TouchableOpacity>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 20, backgroundColor: '#f0f3f5' },
  title: { fontSize: 24, fontWeight: 'bold', textAlign: 'center', marginBottom: 20 },
  tipCard: {
    backgroundColor: '#fff',
    padding: 16,
    borderRadius: 12,
    marginBottom: 12,
    elevation: 3,
    shadowColor: '#000',
    shadowOpacity: 0.1,
    shadowOffset: { width: 0, height: 2 },
    shadowRadius: 4,
  },
  tipText: { fontSize: 16, color: '#333' },
  backButton: {
    marginTop: 20,
    padding: 14,
    backgroundColor: '#1ABC9C',
    borderRadius: 12,
    alignItems: 'center',
  },
  backText: { color: '#fff', fontWeight: 'bold', fontSize: 16 },
});