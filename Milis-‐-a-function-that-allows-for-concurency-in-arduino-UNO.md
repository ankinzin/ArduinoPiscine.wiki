const int task1Interval = 1000; // Task 1 runs every 1 second
const int task2Interval = 500;  // Task 2 runs every 0.5 seconds

unsigned long lastTask1Time = 0;
unsigned long lastTask2Time = 0;

void setup() {
  // Your setup code here
}

void loop() {
  // Task 1: Execute every 1 second
  if (millis() - lastTask1Time >= task1Interval) {
    lastTask1Time = millis();
    performTask1();
  }

  // Task 2: Execute every 0.5 seconds
  if (millis() - lastTask2Time >= task2Interval) {
    lastTask2Time = millis();
    performTask2();
  }

  // Your other code in the loop
  // ...
}

void performTask1() {
  // Code for Task 1
  // ...
}

void performTask2() {
  // Code for Task 2
  // ...
}