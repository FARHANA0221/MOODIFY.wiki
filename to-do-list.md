import React, { useState, useEffect } from 'react';
import { 
  View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet, Platform 
} from 'react-native';
import DateTimePicker, { Event } from '@react-native-community/datetimepicker';
import { useRouter } from 'expo-router';
import { db } from './firebaseConfig'; 
import { collection, addDoc, deleteDoc, doc, onSnapshot } from 'firebase/firestore';

type Task = {
  id: string;
  text: string;
  completed: boolean;
  datetime: string;
};



import React, { useState, useEffect } from 'react';
import { 
  View, Text, TextInput, TouchableOpacity, FlatList, StyleSheet, Platform 
} from 'react-native';
import DateTimePicker, { Event } from '@react-native-community/datetimepicker';
import { useRouter } from 'expo-router';
import { db } from './firebaseConfig'; 
import { collection, addDoc, deleteDoc, doc, onSnapshot } from 'firebase/firestore';

type Task = {
  id: string;
  text: string;
  completed: boolean;
  datetime: string;
};

export default function ToDoListScreen() {
  const router = useRouter();
  const [tasks, setTasks] = useState<Task[]>([]);
  const [inputText, setInputText] = useState('');
  const [date, setDate] = useState<Date | null>(null);
  const [showPicker, setShowPicker] = useState(false);
  const [pickerMode, setPickerMode] = useState<'date' | 'time'>('date');

  
  useEffect(() => {
    const unsubscribe = onSnapshot(collection(db, 'tasks'), snapshot => {
      const fetchedTasks = snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      })) as Task[];
      setTasks(fetchedTasks);
    });

    return () => unsubscribe();
  }, []);

  const onChange = (_event: Event, selectedValue?: Date) => {
    if (!selectedValue) { setShowPicker(false); return; }

    if (pickerMode === 'date') {
      const newDate = new Date(selectedValue);
      setDate(newDate);
      setPickerMode('time');
      setShowPicker(true);
    } else {
      if (date) {
        const newDate = new Date(date);
        newDate.setHours(selectedValue.getHours());
        newDate.setMinutes(selectedValue.getMinutes());
        setDate(newDate);
      }
      setShowPicker(false);
      setPickerMode('date');
    }
  };

  
  const addTask = async () => {
    if (inputText.trim() === '') return alert('Please enter a task.');
    if (!date) return alert('Please select a date & time.');

    try {
      await addDoc(collection(db, 'tasks'), {
        text: inputText,
        completed: false,
        datetime: date.toLocaleString(),
      });
      setInputText('');
      setDate(null);
    } catch (err) {
      console.log('Error adding task:', err);
    }
  };

 
  const toggleComplete = async (id: string) => {
    const taskRef = doc(db, 'tasks', id);
    const task = tasks.find(t => t.id === id);
    if (!task) return;
    try {
      
      await taskRef.update({ completed: !task.completed }); 
    } catch (err) {
      console.log('Error toggling task:', err);
    }
  };

 
  const deleteTask = async (id: string) => {
    try {
      await deleteDoc(doc(db, 'tasks', id));
    } catch (err) {
      console.log('Error deleting task:', err);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>📝 To-Do List</Text>

      <View style={styles.inputContainer}>
        <TextInput
          style={styles.input}
          placeholder="Add a new task..."
          value={inputText}
          onChangeText={setInputText}
        />
        <TouchableOpacity
          style={styles.dateButton}
          onPress={() => { setPickerMode('date'); setShowPicker(true); }}
        >
          <Text style={styles.dateButtonText}>
            {date ? date.toLocaleString() : '📅 Set Date & Time'}
          </Text>
        </TouchableOpacity>
      </View>

      {showPicker && (
        <DateTimePicker
          value={date || new Date()}
          mode={pickerMode}
          display={Platform.OS === 'ios' ? 'spinner' : 'default'}
          onChange={onChange}
        />
      )}

      <TouchableOpacity style={styles.addButton} onPress={addTask}>
        <Text style={styles.addButtonText}>Add Task</Text>
      </TouchableOpacity>

      {tasks.length === 0 ? (
        <Text style={styles.noTasks}>No tasks yet! 🌿</Text>
      ) : (
        <FlatList
          data={tasks}
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => (
            <View style={styles.taskCard}>
              <TouchableOpacity onPress={() => toggleComplete(item.id)} style={{ flex: 1 }}>
                <Text style={[styles.taskText, item.completed && styles.completed]}>
                  {item.text}
                </Text>
                <Text style={styles.taskDate}>{item.datetime}</Text>
              </TouchableOpacity>
              <TouchableOpacity onPress={() => deleteTask(item.id)}>
                <Text style={styles.deleteText}>🗑️</Text>
              </TouchableOpacity>
            </View>
          )}
        />
      )}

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
  inputContainer: { marginBottom: 15 },
  input: { backgroundColor: '#fff', padding: 14, borderRadius: 12, fontSize: 16, marginBottom: 10 },
  dateButton: { backgroundColor: '#3498db', padding: 12, borderRadius: 12, alignItems: 'center' },
  dateButtonText: { color: '#fff', fontWeight: 'bold', fontSize: 15 },
  addButton: { backgroundColor: '#1ABC9C', paddingVertical: 14, borderRadius: 12, alignItems: 'center', marginBottom: 20 },
  addButtonText: { color: '#fff', fontWeight: 'bold', fontSize: 16 },
  taskCard: { flexDirection: 'row', backgroundColor: '#fff', padding: 14, borderRadius: 12, marginBottom: 12, alignItems: 'center', elevation: 2 },
  taskText: { fontSize: 16, color: '#333' },
  completed: { textDecorationLine: 'line-through', color: '#7f8c8d' },
  taskDate: { color: '#555', fontSize: 13, marginTop: 4 },
  deleteText: { fontSize: 18, marginLeft: 10 },
  backButton: { padding: 14, backgroundColor: '#1ABC9C', borderRadius: 12, alignItems: 'center' },
  backText: { color: '#fff', fontWeight: 'bold', fontSize: 16 },
  noTasks: { textAlign: 'center', fontSize: 16, color: '#777', marginTop: 50 },
});



export default function ToDoListScreen() {
  const router = useRouter();
  const [tasks, setTasks] = useState<Task[]>([]);
  const [inputText, setInputText] = useState('');
  const [date, setDate] = useState<Date | null>(null);
  const [showPicker, setShowPicker] = useState(false);
  const [pickerMode, setPickerMode] = useState<'date' | 'time'>('date');

  
  useEffect(() => {
    const unsubscribe = onSnapshot(collection(db, 'tasks'), snapshot => {
      const fetchedTasks = snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      })) as Task[];
      setTasks(fetchedTasks);
    });

    return () => unsubscribe();
  }, []);

  const onChange = (_event: Event, selectedValue?: Date) => {
    if (!selectedValue) { setShowPicker(false); return; }

    if (pickerMode === 'date') {
      const newDate = new Date(selectedValue);
      setDate(newDate);
      setPickerMode('time');
      setShowPicker(true);
    } else {
      if (date) {
        const newDate = new Date(date);
        newDate.setHours(selectedValue.getHours());
        newDate.setMinutes(selectedValue.getMinutes());
        setDate(newDate);
      }
      setShowPicker(false);
      setPickerMode('date');
    }
  };

  
  const addTask = async () => {
    if (inputText.trim() === '') return alert('Please enter a task.');
    if (!date) return alert('Please select a date & time.');

    try {
      await addDoc(collection(db, 'tasks'), {
        text: inputText,
        completed: false,
        datetime: date.toLocaleString(),
      });
      setInputText('');
      setDate(null);
    } catch (err) {
      console.log('Error adding task:', err);
    }
  };

 
  const toggleComplete = async (id: string) => {
    const taskRef = doc(db, 'tasks', id);
    const task = tasks.find(t => t.id === id);
    if (!task) return;
    try {
      
      await taskRef.update({ completed: !task.completed }); 
    } catch (err) {
      console.log('Error toggling task:', err);
    }
  };

 
  const deleteTask = async (id: string) => {
    try {
      await deleteDoc(doc(db, 'tasks', id));
    } catch (err) {
      console.log('Error deleting task:', err);
    }
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>📝 To-Do List</Text>

      <View style={styles.inputContainer}>
        <TextInput
          style={styles.input}
          placeholder="Add a new task..."
          value={inputText}
          onChangeText={setInputText}
        />
        <TouchableOpacity
          style={styles.dateButton}
          onPress={() => { setPickerMode('date'); setShowPicker(true); }}
        >
          <Text style={styles.dateButtonText}>
            {date ? date.toLocaleString() : '📅 Set Date & Time'}
          </Text>
        </TouchableOpacity>
      </View>

      {showPicker && (
        <DateTimePicker
          value={date || new Date()}
          mode={pickerMode}
          display={Platform.OS === 'ios' ? 'spinner' : 'default'}
          onChange={onChange}
        />
      )}

      <TouchableOpacity style={styles.addButton} onPress={addTask}>
        <Text style={styles.addButtonText}>Add Task</Text>
      </TouchableOpacity>

      {tasks.length === 0 ? (
        <Text style={styles.noTasks}>No tasks yet! 🌿</Text>
      ) : (
        <FlatList
          data={tasks}
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => (
            <View style={styles.taskCard}>
              <TouchableOpacity onPress={() => toggleComplete(item.id)} style={{ flex: 1 }}>
                <Text style={[styles.taskText, item.completed && styles.completed]}>
                  {item.text}
                </Text>
                <Text style={styles.taskDate}>{item.datetime}</Text>
              </TouchableOpacity>
              <TouchableOpacity onPress={() => deleteTask(item.id)}>
                <Text style={styles.deleteText}>🗑️</Text>
              </TouchableOpacity>
            </View>
          )}
        />
      )}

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
  inputContainer: { marginBottom: 15 },
  input: { backgroundColor: '#fff', padding: 14, borderRadius: 12, fontSize: 16, marginBottom: 10 },
  dateButton: { backgroundColor: '#3498db', padding: 12, borderRadius: 12, alignItems: 'center' },
  dateButtonText: { color: '#fff', fontWeight: 'bold', fontSize: 15 },
  addButton: { backgroundColor: '#1ABC9C', paddingVertical: 14, borderRadius: 12, alignItems: 'center', marginBottom: 20 },
  addButtonText: { color: '#fff', fontWeight: 'bold', fontSize: 16 },
  taskCard: { flexDirection: 'row', backgroundColor: '#fff', padding: 14, borderRadius: 12, marginBottom: 12, alignItems: 'center', elevation: 2 },
  taskText: { fontSize: 16, color: '#333' },
  completed: { textDecorationLine: 'line-through', color: '#7f8c8d' },
  taskDate: { color: '#555', fontSize: 13, marginTop: 4 },
  deleteText: { fontSize: 18, marginLeft: 10 },
  backButton: { padding: 14, backgroundColor: '#1ABC9C', borderRadius: 12, alignItems: 'center' },
  backText: { color: '#fff', fontWeight: 'bold', fontSize: 16 },
  noTasks: { textAlign: 'center', fontSize: 16, color: '#777', marginTop: 50 },
});
