# checkme
the app that keeps your day clear and fulfilled with no space for procrastination
"use client";

import { useState, useEffect, useRef } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Trash2, Flame, Clock, Calendar, Bell, Check } from "lucide-react";
import { format, isToday, isPast, parseISO } from "date-fns";

interface Task {
  id: string;
  text: string;
  completed: boolean;
  time?: string; // HH:MM format for daily tasks
  date?: string; // YYYY-MM-DD format for scheduled tasks
  alarmTriggered: boolean;
  type: "daily" | "scheduled";
  completedAt?: string; // For logging completion time
}

export default function ScheduledTaskChecklist() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [newTask, setNewTask] = useState("");
  const [newTaskTime, setNewTaskTime] = useState("");
  const [newTaskDate, setNewTaskDate] = useState("");
  const [taskType, setTaskType] = useState<"daily" | "scheduled">("daily");
  const [streak, setStreak] = useState(0);
  const [lastCompletedDate, setLastCompletedDate] = useState<string | null>(null);
  const [showCelebration, setShowCelebration] = useState(false);
  const [currentTime, setCurrentTime] = useState(new Date());
  const [completedTasks, setCompletedTasks] = useState<Task[]>([]); // Log of completed tasks

  // Update current time every minute
  useEffect(() => {
    const timer = setInterval(() => {
      setCurrentTime(new Date());
    }, 60000);
    
    return () => clearInterval(timer);
  }, []);

  // Load data from localStorage on initial render
  useEffect(() => {
    const savedTasks = localStorage.getItem("scheduledTasks");
    const savedStreak = localStorage.getItem("scheduledTaskStreak");
    const savedLastDate = localStorage.getItem("scheduledLastCompletedDate");
    const savedCompletedTasks = localStorage.getItem("completedTasks");

    if (savedTasks) setTasks(JSON.parse(savedTasks));
    if (savedStreak) setStreak(parseInt(savedStreak, 10));
    if (savedLastDate) setLastCompletedDate(savedLastDate);
    if (savedCompletedTasks) setCompletedTasks(JSON.parse(savedCompletedTasks));
  }, []);

  // Save tasks to localStorage whenever they change
  useEffect(() => {
    localStorage.setItem("scheduledTasks", JSON.stringify(tasks));
  }, [tasks]);

  // Save streak data to localStorage whenever it changes
  useEffect(() => {
    localStorage.setItem("scheduledTaskStreak", streak.toString());
    if (lastCompletedDate) {
      localStorage.setItem("scheduledLastCompletedDate", lastCompletedDate);
    }
  }, [streak, lastCompletedDate]);

  // Save completed tasks log
  useEffect(() => {
    localStorage.setItem("completedTasks", JSON.stringify(completedTasks));
  }, [completedTasks]);

  // Check streak status when tasks change
  useEffect(() => {
    if (tasks.length === 0) return;

    // Only count daily tasks for streak
    const dailyTasks = tasks.filter(task => task.type === "daily");
    const allDailyCompleted = dailyTasks.length > 0 && dailyTasks.every(task => task.completed);
    
    const today = new Date().toISOString().split("T")[0];

    if (allDailyCompleted) {
      // Check if we need to increment streak
      if (!lastCompletedDate || lastCompletedDate !== today) {
        // If last completed was yesterday, increment streak
        const yesterday = new Date();
        yesterday.setDate(yesterday.getDate() - 1);
        const yesterdayStr = yesterday.toISOString().split("T")[0];

        if (lastCompletedDate === yesterdayStr) {
          setStreak(prev => prev + 1);
          setShowCelebration(true);
          setTimeout(() => setShowCelebration(false), 2000);
        } else if (!lastCompletedDate) {
          // First time completing all daily tasks
          setStreak(1);
          setShowCelebration(true);
          setTimeout(() => setShowCelebration(false), 2000);
        }

        setLastCompletedDate(today);
      }
    } else {
      // Reset streak if not all daily tasks are completed and it's a new day
      if (lastCompletedDate && lastCompletedDate !== today) {
        setStreak(0);
        setLastCompletedDate(null);
      }
    }
  }, [tasks, lastCompletedDate]);

  // Check for alarms
  useEffect(() => {
    const now = new Date();
    const currentTimeStr = format(now, "HH:mm");
    const today = now.toISOString().split("T")[0];

    tasks.forEach(task => {
      // Skip if already completed or alarm triggered
      if (task.completed || task.alarmTriggered) return;
      
      // Check daily tasks
      if (task.type === "daily" && task.time) {
        if (
          isToday(parseISO(`${today}T${task.time}`)) &&
          task.time === currentTimeStr
        ) {
          triggerAlarm(task);
          setTasks(prev => 
            prev.map(t => 
              t.id === task.id ? { ...t, alarmTriggered: true } : t
            )
          );
        }
      }
      
      // Check scheduled tasks
      if (task.type === "scheduled" && task.date) {
        if (
          task.date === today &&
          now.getHours() >= 9 // Trigger at 9 AM as default reminder time
        ) {
          triggerAlarm(task);
          setTasks(prev => 
            prev.map(t => 
              t.id === task.id ? { ...t, alarmTriggered: true } : t
            )
          );
        }
      }
    });
  }, [currentTime, tasks]);

  const triggerAlarm = (task: Task) => {
    // Create notification
    if (Notification.permission === "granted") {
      new Notification("Task Reminder", {
        body: `It's time for: ${task.text}`,
        icon: "/favicon.ico"
      });
    }
    
    // Play sound (in a real app, you'd use a proper audio file)
    console.log(`🔔 ALARM: ${task.text} - Type: ${task.type}`);
  };

  const addTask = () => {
    if (newTask.trim() === "") return;
    
    let task: Task;
    
    if (taskType === "daily") {
      if (newTaskTime === "") return;
      
      task = {
        id: Date.now().toString(),
        text: newTask.trim(),
        completed: false,
        time: newTaskTime,
        alarmTriggered: false,
        type: "daily"
      };
    } else {
      if (newTaskDate === "") return;
      
      task = {
        id: Date.now().toString(),
        text: newTask.trim(),
        completed: false,
        date: newTaskDate,
        alarmTriggered: false,
        type: "scheduled"
      };
    }
    
    setTasks([...tasks, task]);
    setNewTask("");
    setNewTaskTime("");
    setNewTaskDate("");
  };

  const toggleTask = (id: string) => {
    const taskToToggle = tasks.find(task => task.id === id);
    
    if (taskToToggle && !taskToToggle.completed) {
      // Marking as completed - add to log
      const completedTask = {
        ...taskToToggle,
        completed: true,
        completedAt: new Date().toISOString()
      };
      
      setCompletedTasks(prev => [...prev, completedTask]);
    }
    
    setTasks(tasks.map(task => 
      task.id === id ? { 
        ...task, 
        completed: !task.completed,
        completedAt: !task.completed ? new Date().toISOString() : undefined
      } : task
    ));
  };

  const deleteTask = (id: string) => {
    setTasks(tasks.filter(task => task.id !== id));
  };

  const handleKeyPress = (e: React.KeyboardEvent) => {
    if (e.key === "Enter") {
      addTask();
    }
  };

  // Separate tasks into daily and scheduled
  const dailyTasks = tasks.filter(task => task.type === "daily");
  const scheduledTasks = tasks.filter(task => task.type === "scheduled");
  
  const allDailyCompleted = dailyTasks.length > 0 && 
    dailyTasks.every(task => task.completed);
  
  const overdueTasks = scheduledTasks.filter(
    task => task.date && isPast(parseISO(task.date)) && !task.completed
  );

  // Request notification permission
  useEffect(() => {
    if (Notification.permission === "default") {
      Notification.requestPermission();
    }
  }, []);

  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 p-4">
      <div className="max-w-6xl mx-auto">
        {/* Header with streak counter */}
        <div className="text-center mb-8 mt-6">
          <h1 className="text-3xl font-bold text-gray-800 mb-2">Scheduled Task Checklist</h1>
          <div className="relative inline-block">
            <div className="flex items-center justify-center bg-white rounded-full px-6 py-3 shadow-lg">
              <Flame className={`h-6 w-6 mr-2 ${streak > 0 ? "text-orange-500" : "text-gray-300"}`} />
              <span className="text-2xl font-bold text-gray-800">{streak}</span>
              <span className="ml-2 text-gray-600">day streak</span>
            </div>
            
            {showCelebration && (
              <div className="absolute -top-6 left-1/2 transform -translate-x-1/2 animate-bounce">
                <div className="text-orange-500 font-bold">🔥 Streak!</div>
              </div>
            )}
          </div>
        </div>

        {/* Task input section */}
        <Card className="mb-8 shadow-md">
          <CardHeader>
            <CardTitle>Add New Task</CardTitle>
          </CardHeader>
          <CardContent>
            <div className="space-y-4">
              <div className="flex gap-2">
                <Button 
                  variant={taskType === "daily" ? "default" : "outline"}
                  onClick={() => setTaskType("daily")}
                  className="flex-1"
                >
                  <Clock className="h-4 w-4 mr-2" />
                  Daily Task
                </Button>
                <Button 
                  variant={taskType === "scheduled" ? "default" : "outline"}
                  onClick={() => setTaskType("scheduled")}
                  className="flex-1"
                >
                  <Calendar className="h-4 w-4 mr-2" />
                  Scheduled Task
                </Button>
              </div>
              
              <Input
                type="text"
                value={newTask}
                onChange={(e) => setNewTask(e.target.value)}
                onKeyPress={handleKeyPress}
                placeholder="What needs to be done?"
              />
              
              {taskType === "daily" ? (
                <div className="flex gap-2">
                  <div className="relative flex-1">
                    <Input
                      type="time"
                      value={newTaskTime}
                      onChange={(e) => setNewTaskTime(e.target.value)}
                      className="pl-10"
                    />
                    <Clock className="absolute left-3 top-1/2 transform -translate-y-1/2 h-4 w-4 text-gray-500" />
                  </div>
                </div>
              ) : (
                <div className="flex gap-2">
                  <div className="relative flex-1">
                    <Input
                      type="date"
                      value={newTaskDate}
                      onChange={(e) => setNewTaskDate(e.target.value)}
                      min={format(new Date(), "yyyy-MM-dd")}
                      className="pl-10"
                    />
                    <Calendar className="absolute left-3 top-1/2 transform -translate-y-1/2 h-4 w-4 text-gray-500" />
                  </div>
                </div>
              )}
              
              <Button 
                onClick={addTask} 
                className="w-full bg-indigo-600 hover:bg-indigo-700"
              >
                Add Task
              </Button>
            </div>
          </CardContent>
        </Card>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          {/* Daily Tasks */}
          <div className="lg:col-span-2">
            <Card className="shadow-md mb-6">
              <CardHeader>
                <CardTitle className="flex justify-between items-center">
                  <span className="flex items-center">
                    <Clock className="h-5 w-5 mr-2 text-indigo-600" />
                    Daily Tasks
                  </span>
                  <span className="text-sm font-normal text-gray-500">
                    {dailyTasks.filter(t => t.completed).length} of {dailyTasks.length} completed
                  </span>
                </CardTitle>
              </CardHeader>
              <CardContent>
                {dailyTasks.length === 0 ? (
                  <div className="text-center py-8 text-gray-500">
                    <p>No daily tasks yet. Add your first task!</p>
                  </div>
                ) : (
                  <ul className="space-y-3">
                    {dailyTasks.map((task) => {
                      const taskTime = new Date();
                      const [hours, minutes] = task.time!.split(":").map(Number);
                      taskTime.setHours(hours, minutes, 0, 0);
                      const isOverdue = !task.completed && taskTime < new Date();
                      
                      return (
                        <li 
                          key={task.id} 
                          className={`flex items-center justify-between p-3 rounded-lg transition-all ${
                            task.completed 
                              ? "bg-green-50 border border-green-200" 
                              : isOverdue
                                ? "bg-red-50 border border-red-200"
                                : "bg-white border border-gray-200"
                          }`}
                        >
                          <div className="flex items-center">
                            <Button
                              variant="ghost"
                              size="sm"
                              onClick={() => toggleTask(task.id)}
                              className={`p-0 h-auto ${
                                task.completed 
                                  ? "text-green-600 hover:text-green-700" 
                                  : "text-gray-500 hover:text-indigo-600"
                              }`}
                            >
                              {task.completed ? (
                                <Check className="h-5 w-5" />
                              ) : (
                                <div className="h-5 w-5 border border-gray-300 rounded" />
                              )}
                            </Button>
                            <div className="ml-3">
                              <span 
                                className={`text-gray-800 ${
                                  task.completed ? "line-through text-gray-500" : ""
                                }`}
                              >
                                {task.text}
                              </span>
                              <div className="flex items-center text-sm text-gray-500 mt-1">
                                <Clock className="h-3 w-3 mr-1" />
                                <span>{task.time}</span>
                                {isOverdue && !task.completed && (
                                  <span className="ml-2 text-red-500 flex items-center">
                                    <Bell className="h-3 w-3 mr-1" />
                                    Overdue
                                  </span>
                                )}
                              </div>
                            </div>
                          </div>
                          <Button
                            variant="ghost"
                            size="sm"
                            onClick={() => deleteTask(task.id)}
                            className="text-gray-500 hover:text-red-500"
                          >
                            <Trash2 className="h-4 w-4" />
                          </Button>
                        </li>
                      );
                    })}
                  </ul>
                )}
              </CardContent>
            </Card>

            {/* Scheduled Tasks */}
            <Card className="shadow-md">
              <CardHeader>
                <CardTitle className="flex justify-between items-center">
                  <span className="flex items-center">
                    <Calendar className="h-5 w-5 mr-2 text-indigo-600" />
                    Scheduled Tasks
                  </span>
                  <span className="text-sm font-normal text-gray-500">
                    {scheduledTasks.filter(t => t.completed).length} of {scheduledTasks.length} completed
                  </span>
                </CardTitle>
              </CardHeader>
              <CardContent>
                {scheduledTasks.length === 0 ? (
                  <div className="text-center py-8 text-gray-500">
                    <p>No scheduled tasks yet. Add your first task!</p>
                  </div>
                ) : (
                  <ul className="space-y-3">
                    {scheduledTasks.map((task) => {
                      const isOverdue = task.date && 
                        isPast(parseISO(task.date)) && 
                        !task.completed;
                      
                      return (
                        <li 
                          key={task.id} 
                          className={`flex items-center justify-between p-3 rounded-lg transition-all ${
                            task.completed 
                              ? "bg-green-50 border border-green-200" 
                              : isOverdue
                                ? "bg-red-50 border border-red-200"
                                : "bg-white border border-gray-200"
                          }`}
                        >
                          <div className="flex items-center">
                            <Button
                              variant="ghost"
                              size="sm"
                              onClick={() => toggleTask(task.id)}
                              className={`p-0 h-auto ${
                                task.completed 
                                  ? "text-green-600 hover:text-green-700" 
                                  : "text-gray-500 hover:text-indigo-600"
                              }`}
                            >
                              {task.completed ? (
                                <Check className="h-5 w-5" />
                              ) : (
                                <div className="h-5 w-5 border border-gray-300 rounded" />
                              )}
                            </Button>
                            <div className="ml-3">
                              <span 
                                className={`text-gray-800 ${
                                  task.completed ? "line-through text-gray-500" : ""
                                }`}
                              >
                                {task.text}
                              </span>
                              <div className="flex items-center text-sm text-gray-500 mt-1">
                                <Calendar className="h-3 w-3 mr-1" />
                                <span>
                                  {task.date 
                                    ? format(parseISO(task.date), "MMM d, yyyy") 
                                    : "No date"}
                                </span>
                                {isOverdue && !task.completed && (
                                  <span className="ml-2 text-red-500 flex items-center">
                                    <Bell className="h-3 w-3 mr-1" />
                                    Overdue
                                  </span>
                                )}
                              </div>
                            </div>
                          </div>
                          <Button
                            variant="ghost"
                            size="sm"
                            onClick={() => deleteTask(task.id)}
                            className="text-gray-500 hover:text-red-500"
                          >
                            <Trash2 className="h-4 w-4" />
                          </Button>
                        </li>
                      );
                    })}
                  </ul>
                )}
              </CardContent>
            </Card>
          </div>

          {/* Completed Tasks Log */}
          <div>
            <Card className="shadow-md">
              <CardHeader>
                <CardTitle className="flex items-center">
                  <Bell className="h-5 w-5 mr-2 text-indigo-600" />
                  Completed Tasks Log
                </CardTitle>
              </CardHeader>
              <CardContent>
                {completedTasks.length === 0 ? (
                  <div className="text-center py-8 text-gray-500">
                    <p>No completed tasks yet.</p>
                  </div>
                ) : (
                  <div className="max-h-[600px] overflow-y-auto">
                    <ul className="space-y-3">
                      {[...completedTasks]
                        .sort((a, b) => 
                          (b.completedAt || "").localeCompare(a.completedAt || "")
                        )
                        .map((task) => (
                          <li 
                            key={`${task.id}-${task.completedAt}`} 
                            className="p-3 bg-green-50 border border-green-200 rounded-lg"
                          >
                            <div className="font-medium text-gray-800 line-through">
                              {task.text}
                            </div>
                            <div className="flex items-center text-sm text-gray-600 mt-1">
                              {task.type === "daily" ? (
                                <>
                                  <Clock className="h-3 w-3 mr-1" />
                                  <span>{task.time}</span>
                                </>
                              ) : (
                                <>
                                  <Calendar className="h-3 w-3 mr-1" />
                                  <span>
                                    {task.date 
                                      ? format(parseISO(task.date), "MMM d, yyyy") 
                                      : "No date"}
                                  </span>
                                </>
                              )}
                              <span className="mx-2">•</span>
                              <span>
                                {task.completedAt 
                                  ? format(parseISO(task.completedAt), "MMM d, h:mm a") 
                                  : ""}
                              </span>
                            </div>
                          </li>
                        ))}
                    </ul>
                  </div>
                )}
              </CardContent>
            </Card>

            {/* Stats Dashboard */}
            <Card className="shadow-md mt-6">
              <CardHeader>
                <CardTitle>Task Statistics</CardTitle>
              </CardHeader>
              <CardContent>
                <div className="grid grid-cols-2 gap-4">
                  <div className="text-center p-4 bg-indigo-50 rounded-lg">
                    <div className="text-2xl font-bold text-indigo-600">{streak}</div>
                    <div className="text-gray-600">Day Streak</div>
                  </div>
                  
                  <div className="text-center p-4 bg-green-50 rounded-lg">
                    <div className="text-2xl font-bold text-green-600">
                      {tasks.filter(t => t.completed).length}
                    </div>
                    <div className="text-gray-600">Completed</div>
                  </div>
                  
                  <div className="text-center p-4 bg-blue-50 rounded-lg">
                    <div className="text-2xl font-bold text-blue-600">
                      {tasks.length}
                    </div>
                    <div className="text-gray-600">Total Tasks</div>
                  </div>
                  
                  <div className="text-center p-4 bg-red-50 rounded-lg">
                    <div className="text-2xl font-bold text-red-600">
                      {overdueTasks.length}
                    </div>
                    <div className="text-gray-600">Overdue</div>
                  </div>
                </div>
              </CardContent>
            </Card>
          </div>
        </div>

        {/* Status messages */}
        <div className="mt-6 text-center">
          {allDailyCompleted ? (
            <p className="text-green-600 font-medium">
              🎉 All daily tasks completed! Your streak is safe for today.
            </p>
          ) : dailyTasks.length > 0 ? (
            <p className="text-gray-600">
              Complete all daily tasks to maintain your streak!
            </p>
          ) : (
            <p className="text-gray-600">
              Add daily tasks to start building your streak
            </p>
          )}
          
          {overdueTasks.length > 0 && (
            <p className="text-red-600 mt-2">
              ⚠️ You have {overdueTasks.length} overdue task{overdueTasks.length > 1 ? 's' : ''}!
            </p>
          )}
        </div>
        
        {/* Current time display */}
        <div className="mt-8 text-center text-sm text-gray-500">
          Current time: {format(currentTime, "MMM d, yyyy h:mm a")}
        </div>
      </div>
    </div>
  );
}
