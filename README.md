# Language-Learning-App
import React, { useEffect, useMemo, useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Input } from "@/components/ui/input";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";
import { Progress } from "@/components/ui/progress";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { Volume2, Play, ChevronLeft, ChevronRight, Plus, Save, GraduationCap } from "lucide-react";
import { motion } from "framer-motion";

/**
 * Language Learning App
 * Features:
 * - Choose learning language (with TTS pronunciation via Web Speech API)
 * - Categories: Vocabulary, Phrases, Grammar
 * - Daily lessons: rotating set of cards per category
 * - Flashcards: show translation, play pronunciation
 * - Quiz mode: multiple choice quiz, score & progress tracking
 * - Add/Edit/Delete custom items
 * - Local persistence via localStorage ("langlearn-state")
 * - Optional Firebase sync scaffolding (commented)
 */

// ---------------- Sample Curriculum ----------------
const seedData = {
  es: {
    name: "Spanish",
    categories: {
      vocabulary: [
        { base: "apple", target: "manzana" },
        { base: "book", target: "libro" },
        { base: "water", target: "agua" },
        { base: "bread", target: "pan" },
        { base: "coffee", target: "café" },
        { base: "house", target: "casa" },
        { base: "school", target: "escuela" },
        { base: "city", target: "ciudad" },
        { base: "morning", target: "mañana" },
        { base: "night", target: "noche" },
      ],
      phrases: [
        { base: "Good morning", target: "Buenos días" },
        { base: "Thank you", target: "Gracias" },
        { base: "How are you?", target: "¿Cómo estás?" },
        { base: "See you later", target: "Hasta luego" },
        { base: "Excuse me", target: "Perdón" },
      ],
      grammar: [
        { base: "to be (ser)", target: "yo soy, tú eres, él/ella es, nosotros somos" },
        { base: "to have (tener)", target: "yo tengo, tú tienes, él/ella tiene" },
        { base: "present tense endings -ar", target: "o, as, a, amos, áis, an" },
      ],
    },
    ttsLang: "es-ES",
  },
  fr: {
    name: "French",
    categories: {
      vocabulary: [
        { base: "apple", target: "pomme" },
        { base: "book", target: "livre" },
        { base: "water", target: "eau" },
        { base: "bread", target: "pain" },
        { base: "coffee", target: "café" },
      ],
      phrases: [
        { base: "Good morning", target: "Bonjour" },
        { base: "Thank you", target: "Merci" },
        { base: "How are you?", target: "Comment ça va ?" },
      ],
      grammar: [
        { base: "to be (être)", target: "je suis, tu es, il/elle est, nous sommes" },
      ],
    },
    ttsLang: "fr-FR",
  },
  de: {
    name: "German",
    categories: {
      vocabulary: [
        { base: "apple", target: "Apfel" },
        { base: "book", target: "Buch" },
        { base: "water", target: "Wasser" },
      ],
      phrases: [
        { base: "Thank you", target: "Danke" },
        { base: "Good night", target: "Gute Nacht" },
      ],
      grammar: [
        { base: "to be (sein)", target: "ich bin, du bist, er/sie ist" },
      ],
    },
    ttsLang: "de-DE",
  },
};

// ---------------- Utilities ----------------
const STORAGE_KEY = "langlearn-state";
const defaultLang = "es";

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return null;
    return JSON.parse(raw);
  } catch (e) {
    return null;
  }
}

function saveState(state) {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  } catch (e) {}
}

function speak(text, lang) {
  if (!("speechSynthesis" in window)) return;
  const utter = new SpeechSynthesisUtterance(text);
  if (lang) utter.lang = lang;
  window.speechSynthesis.cancel();
  window.speechSynthesis.speak(utter);
}

function pickDaily(items, count = 5, seed = new Date()) {
  if (!items || items.length === 0) return [];
  const day = Math.floor(seed.getTime() / (24 * 60 * 60 * 1000));
  const start = day % items.length;
  const out = [];
  for (let i = 0; i < Math.min(count, items.length); i++) {
    out.push(items[(start + i) % items.length]);
  }
  return out;
}

function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

// ---------------- Main Component ----------------
export default function LanguageLearningApp() {
  const persisted = loadState();
  const [lang, setLang] = useState(persisted?.lang || defaultLang);
  const [data, setData] = useState(persisted?.data || seedData);
  const [category, setCategory] = useState(persisted?.category || "vocabulary");
  const [index, setIndex] = useState(0);
  const [showAnswer, setShowAnswer] = useState(false);
  const [quizMode, setQuizMode] = useState(false);
  const [quizQ, setQuizQ] = useState(null);
  const [score, setScore] = useState(persisted?.score || { vocabulary: 0, phrases: 0, grammar: 0, total: 0 });
  const [attempts, setAttempts] = useState(persisted?.attempts || { vocabulary: 0, phrases: 0, grammar: 0, total: 0 });
  const [custom, setCustom] = useState({ base: "", target: "" });

  // Persist
  useEffect(() => {
    saveState({ lang, data, category, score, attempts });
  }, [lang, data, category, score, attempts]);

  const langPack = data[lang];
  const ttsLang = langPack.ttsLang;

  const items = langPack.categories[category] || [];
  const daily = useMemo(() => pickDaily(items, 6, new Date()), [items]);
  const current = daily[index % (daily.length || 1)];

  const progressPct = useMemo(() => {
    const a = attempts[category] || 0;
    const s = score[category] || 0;
    if (a === 0) return 0;
    return Math.round((s / a) * 100);
  }, [attempts, score, category]);

  function nextCard() {
    setShowAnswer(false);
    setIndex((i) => (i + 1) % (daily.length || 1));
  }
  function prevCard() {
    setShowAnswer(false);
    setIndex((i) => (i - 1 + (daily.length || 1)) % (daily.length || 1));
  }

  function startQuiz() {
    if (!items.length) return;
    const qItem = items[Math.floor(Math.random() * items.length)];
    const distractors = shuffle(items.filter((x) => x.target !== qItem.target)).slice(0, 3);
    const options = shuffle([qItem.target, ...distractors.map((d) => d.target)]);
    setQuizQ({ prompt: qItem.base, answer: qItem.target, options });
    setQuizMode(true);
  }

  function submitQuiz(choice) {
    const isCorrect = choice === quizQ.answer;
    setScore((s) => ({ ...s, [category]: (s[category] || 0) + (isCorrect ? 1 : 0), total: s.total + (isCorrect ? 1 : 0) }));
    setAttempts((a) => ({ ...a, [category]: (a[category] || 0) + 1, total: a.total + 1 }));
    // next question
    setTimeout(() => startQuiz(), 350);
  }

  function addCustom() {
    if (!custom.base.trim() || !custom.target.trim()) return;
    setData((d) => {
      const copy = { ...d };
      copy[lang] = { ...copy[lang], categories: { ...copy[lang].categories } };
      copy[lang].categories[category] = [
        ...(copy[lang].categories[category] || []),
        { base: custom.base.trim(), target: custom.target.trim() },
      ];
      return copy;
    });
    setCustom({ base: "", target: "" });
  }

  function deleteItem(idx) {
    setData((d) => {
      const copy = { ...d };
      const arr = [...(copy[lang].categories[category] || [])];
      arr.splice(idx, 1);
      copy[lang] = { ...copy[lang], categories: { ...copy[lang].categories, [category]: arr } };
      return copy;
    });
    setIndex(0);
    setShowAnswer(false);
  }

  function editItem(idx) {
    const item = (data[lang].categories[category] || [])[idx];
    const nb = prompt("Edit base text", item?.base || "");
    const nt = prompt("Edit translation", item?.target || "");
    if (nb && nt) {
      setData((d) => {
        const copy = { ...d };
        const arr = [...(copy[lang].categories[category] || [])];
        arr[idx] = { base: nb, target: nt };
        copy[lang] = { ...copy[lang], categories: { ...copy[lang].categories, [category]: arr } };
        return copy;
      });
    }
  }

  // ---------------- UI ----------------
  return (
    <div className="mx-auto max-w-3xl p-4 sm:p-6">
      <header className="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 mb-4">
        <div>
          <h1 className="text-2xl font-bold tracking-tight">🧠 Language Learning App</h1>
          <p className="text-sm text-muted-foreground">Daily lessons, flashcards, quizzes, and progress tracking.</p>
        </div>
        <div className="flex items-center gap-2">
          <Select value={lang} onValueChange={(v) => { setLang(v); setIndex(0); }}>
            <SelectTrigger className="w-44"><SelectValue placeholder="Language" /></SelectTrigger>
            <SelectContent>
              {Object.entries(data).map(([code, pack]) => (
                <SelectItem key={code} value={code}>{pack.name}</SelectItem>
              ))}
            </SelectContent>
          </Select>
          <Button variant="secondary" onClick={() => { localStorage.removeItem(STORAGE_KEY); window.location.reload(); }} title="Reset all progress">
            Reset
          </Button>
        </div>
      </header>

      <Tabs value={category} onValueChange={(v) => { setCategory(v); setIndex(0); setShowAnswer(false); }} className="w-full">
        <TabsList className="grid w-full grid-cols-3">
          <TabsTrigger value="vocabulary">Vocabulary</TabsTrigger>
          <TabsTrigger value="phrases">Phrases</TabsTrigger>
          <TabsTrigger value="grammar">Grammar</TabsTrigger>
        </TabsList>

        {/* Progress */}
        <div className="mt-4 flex items-center gap-3">
          <GraduationCap className="h-4 w-4" />
          <div className="w-full">
            <Progress value={progressPct} />
            <div className="text-xs text-muted-foreground mt-1">Accuracy: {progressPct}% • {score[category] || 0}/{attempts[category] || 0} correct</div>
          </div>
          <Button variant="outline" onClick={startQuiz}>Start Quiz</Button>
        </div>

        {/* Daily Lesson / Flashcards */}
        <TabsContent value="vocabulary" className="mt-6">
          <Lesson
            title="Daily Vocabulary"
            daily={daily}
            index={index}
            showAnswer={showAnswer}
            setShowAnswer={setShowAnswer}
            nextCard={nextCard}
            prevCard={prevCard}
            ttsLang={ttsLang}
            onEdit={editItem}
            onDelete={deleteItem}
          />
        </TabsContent>
        <TabsContent value="phrases" className="mt-6">
          <Lesson
            title="Daily Phrases"
            daily={daily}
            index={index}
            showAnswer={showAnswer}
            setShowAnswer={setShowAnswer}
            nextCard={nextCard}
            prevCard={prevCard}
            ttsLang={ttsLang}
            onEdit={editItem}
            onDelete={deleteItem}
          />
        </TabsContent>
        <TabsContent value="grammar" className="mt-6">
          <Lesson
            title="Daily Grammar"
            daily={daily}
            index={index}
            showAnswer={showAnswer}
            setShowAnswer={setShowAnswer}
            nextCard={nextCard}
            prevCard={prevCard}
            ttsLang={ttsLang}
            onEdit={editItem}
            onDelete={deleteItem}
          />
        </TabsContent>
      </Tabs>

      {/* Add custom item */}
      <Card className="mt-6">
        <CardHeader>
          <CardTitle className="text-lg">Add Your Own ({category})</CardTitle>
        </CardHeader>
        <CardContent className="flex flex-col sm:flex-row gap-3">
          <Input placeholder="Base (English)" value={custom.base} onChange={(e) => setCustom((c) => ({ ...c, base: e.target.value }))} />
          <Input placeholder={`Translation (${langPack.name})`} value={custom.target} onChange={(e) => setCustom((c) => ({ ...c, target: e.target.value }))} />
          <Button onClick={addCustom}><Plus className="h-4 w-4 mr-1"/>Add</Button>
        </CardContent>
      </Card>

      {/* Quiz Drawer */}
      {quizMode && (
        <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} className="fixed bottom-4 left-1/2 -translate-x-1/2 w-[95%] sm:w-[560px]">
          <Card className="shadow-2xl border-2">
            <CardHeader>
              <CardTitle className="text-base">Quick Quiz</CardTitle>
            </CardHeader>
            <CardContent>
              {quizQ && (
                <div>
                  <div className="text-sm text-muted-foreground mb-1">Select the correct translation</div>
                  <div className="text-xl font-semibold mb-3">{quizQ.prompt}</div>
                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    {quizQ.options.map((opt, i) => (
                      <Button key={i} variant="secondary" className="justify-start" onClick={() => submitQuiz(opt)}>
                        {opt}
                      </Button>
                    ))}
                  </div>
                  <div className="mt-4 flex justify-between">
                    <Button variant="outline" onClick={() => setQuizMode(false)}>Close</Button>
                    <Button onClick={startQuiz}><Play className="h-4 w-4 mr-1"/>Next</Button>
                  </div>
                </div>
              )}
            </CardContent>
          </Card>
        </motion.div>
      )}

      {/* Firebase Sync (optional) */}
      <details className="mt-8 cursor-pointer">
        <summary className="font-semibold">Optional: Sync with Firebase (click to expand)</summary>
        <div className="text-sm text-muted-foreground mt-2 space-y-3">
          <p>
            This app saves your progress locally. To sync across devices, wire up Firebase.
          </p>
          <pre className="whitespace-pre-wrap p-3 rounded-md border overflow-x-auto text-xs">{`
// 1) npm i firebase
// 2) Create a project and a Firestore DB, then paste your config below.
// 3) Replace the save/load calls with Firestore reads/writes.

/*
import { initializeApp } from 'firebase/app';
import { getFirestore, doc, setDoc, getDoc } from 'firebase/firestore';

const firebaseConfig = {
  apiKey: "<your>",
  authDomain: "<your>",
  projectId: "<your>",
};
const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

async function cloudSave(userId, state) {
  await setDoc(doc(db, 'langlearn', userId), state, { merge: true });
}
async function cloudLoad(userId) {
  const snap = await getDoc(doc(db, 'langlearn', userId));
  return snap.exists() ? snap.data() : null;
}
*/`}</pre>
        </div>
      </details>

      <footer className="text-xs text-muted-foreground mt-10 text-center">
        Built with ❤️ using React, Tailwind, shadcn/ui, and Web Speech API.
      </footer>
    </div>
  );
}

function Lesson({ title, daily, index, showAnswer, setShowAnswer, nextCard, prevCard, ttsLang, onEdit, onDelete }) {
  const item = daily[index] || null;
  return (
    <Card className="overflow-hidden">
      <CardHeader className="pb-2">
        <CardTitle className="text-lg">{title}</CardTitle>
      </CardHeader>
      <CardContent>
        {item ? (
          <div className="space-y-4">
            <motion.div initial={{ rotateY: 0 }} animate={{ rotateY: showAnswer ? 180 : 0 }} transition={{ duration: 0.4 }} className="relative">
              <div className="min-h-[120px] rounded-2xl p-6 shadow-inner border flex flex-col items-center justify-center text-center">
                <div className="text-sm text-muted-foreground mb-2">{showAnswer ? "Translation" : "Prompt"}</div>
                <div className="text-2xl font-bold leading-snug">{showAnswer ? item.target : item.base}</div>
              </div>
            </motion.div>
            <div className="flex flex-wrap gap-2 justify-center">
              <Button onClick={() => setShowAnswer((v) => !v)}>{showAnswer ? "Hide" : "Show"} Answer</Button>
              <Button variant="secondary" onClick={() => speak(item.target, ttsLang)}><Volume2 className="h-4 w-4 mr-1"/>Pronounce</Button>
            </div>
            <div className="flex justify-between">
              <Button variant="outline" onClick={prevCard}><ChevronLeft className="h-4 w-4 mr-1"/>Previous</Button>
              <div className="flex gap-2">
                <Button variant="secondary" onClick={() => onEdit(index)}><Save className="h-4 w-4 mr-1"/>Edit</Button>
                <Button variant="destructive" onClick={() => onDelete(index)}>Delete</Button>
              </div>
              <Button variant="outline" onClick={nextCard}>Next<ChevronRight className="h-4 w-4 ml-1"/></Button>
            </div>
          </div>
        ) : (
          <div className="text-muted-foreground">No items for today — add some below!</div>
        )}
      </CardContent>
    </Card>
  );
}