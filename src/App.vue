<template>
  <div class="todo-container" style="max-width: 600px; margin: 50px auto; padding: 20px; border: 1px solid #eee; border-radius: 8px;">
    <h2>Vue3 + TS 待办清单</h2>
    
    <!-- 新增待办输入框 -->
    <div class="todo-add" style="margin-bottom: 20px; display: flex; gap: 10px;">
      <input
        v-model="newTodoText"
        type="text"
        placeholder="请输入待办事项..."
        style="flex: 1; padding: 8px; border: 1px solid #ddd; border-radius: 4px;"
        @keyup.enter="addTodo"
      />
      <button @click="addTodo" style="padding: 8px 16px; background: #42b983; color: white; border: none; border-radius: 4px; cursor: pointer;">
        添加
      </button>
    </div>

    <!-- 待办列表 -->
    <div class="todo-list" v-if="todoList.length > 0">
      <div 
        class="todo-item" 
        v-for="todo in todoList" 
        :key="todo.id"
        style="display: flex; align-items: center; padding: 10px; border-bottom: 1px solid #eee; gap: 10px;"
      >
        <!-- 标记完成复选框 -->
        <input
          type="checkbox"
          v-model="todo.completed"
          style="width: 18px; height: 18px;"
        />
        <!-- 待办文本（完成时加删除线） -->
        <span 
          style="flex: 1;"
          :style="{ textDecoration: todo.completed ? 'line-through' : 'none', color: todo.completed ? '#999' : '#333' }"
        >
          {{ todo.text }}
        </span>
        <!-- 删除按钮 -->
        <button 
          @click="deleteTodo(todo.id)"
          style="padding: 4px 8px; background: #ff4444; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 12px;"
        >
          删除
        </button>
      </div>
    </div>

    <!-- 空列表提示 -->
    <div v-else style="text-align: center; color: #999; padding: 20px;">
      暂无待办事项，添加一个吧～
    </div>
  </div>
</template>

<script setup lang="ts">
// 1. 定义待办事项的类型（TS 核心：类型约束）
interface Todo {
  id: number;       // 唯一标识
  text: string;     // 待办文本
  completed: boolean; // 是否完成
}

// 2. 导入 Vue3 响应式 API
import { ref } from 'vue';

// 3. 响应式数据定义
// 新待办输入框的文本
const newTodoText = ref('');
// 待办列表（数组，元素类型为 Todo）
const todoList = ref<Todo[]>([]);

// 4. 核心方法
// 添加待办
const addTodo = () => {
  // 去除首尾空格，空内容不添加
  const text = newTodoText.value.trim();
  if (!text) return;

  // 生成唯一 ID（用时间戳简化实现）
  const newTodo: Todo = {
    id: Date.now(),
    text,
    completed: false
  };

  // 添加到列表
  todoList.value.push(newTodo);
  // 清空输入框
  newTodoText.value = '';
};

// 删除待办
const deleteTodo = (id: number) => {
  // 过滤掉对应 ID 的待办
  todoList.value = todoList.value.filter(todo => todo.id !== id);
};
</script>