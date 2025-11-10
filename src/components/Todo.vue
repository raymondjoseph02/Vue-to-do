<script setup>
import { ref, watch } from "vue";
import { v4 as uuidv4 } from "uuid";
import IconTrashBin from "./icons/iconTrashBin.vue";
import IconEditPen from "./icons/iconEditPen.vue";
// Reactive refs for input fields
const title = ref("");
const date = ref("");
const time = ref("");
const selectedList = ref([]);
const isEdit = ref(false);
const editId = ref("");

// Reactive object for error messages
const errorMessage = ref({
  titleError: "",
  dateError: "",
  timeError: "",
});

// Array to store todos
const todos = ref([]);

// Input handlers
const handleSetTitle = (e) => {
  title.value = e.target.value;
};

const handleDate = (e) => {
  date.value = e.target.value;
};

const handleTime = (e) => {
  time.value = e.target.value;
};

// Watch inputs and clear errors when the user types
watch([title, date, time], () => {
  errorMessage.value = {
    titleError: "",
    dateError: "",
    timeError: "",
  };
});

// watch(KeyboardEvent(onkeydown), () => {
//   KeyboardEvent(onkeydown) === "enter";
// });

// Add a new todo
const handleAddTodo = () => {
  // Validate inputs
  if (!title.value) {
    errorMessage.value = {
      titleError: !title.value ? "Title is required" : "",
      dateError: !date.value ? "Date is required" : "",
      timeError: !time.value ? "Time is required" : "",
    };
    return;
  }

  if (isEdit.value === true) {
    handleSaveEdit();
    return;
  }

  // Add todo with actual values
  const todo = {
    id: uuidv4(),
    name: title.value,
    date: date.value,
    time: time.value,
  };

  todos.value = [...todos.value, todo];

  // Reset input fields
  title.value = "";
  date.value = "";
  time.value = "";
  isEdit.value = false;
};

// select
const toggleSelect = (id) => {
  if (!id) {
    return;
  }
  selectedList.value = [...selectedList.value, id];
};

const bulkDelete = () => {
  if (selectedList.value.length === 0) {
    return;
  }

  const updatedTodos = todos.value.filter((todo) => {
    return !selectedList.value.includes(todo.id);
  });

  todos.value = updatedTodos;
};

const handleDelete = (id) => {
  const updatedTodos = todos.value.filter((todo) => todo.id !== id);
  todos.value = updatedTodos;
};

const handleEdit = (id) => {
  isEdit.value = true;
  editId.value = id;

  if (editId.value !== "") {
    const edit = todos.value.filter((todo) => todo.id === editId.value);

    title.value = edit[0].name;
  }
};

const handleSaveEdit = () => {
  todos.value = todos.value.map((todo) => {
    if (todo.id === editId.value) {
      return {
        ...todo,
        name: title.value,
        date: date.value,
        time: time.value,
      };
    }
    return todo;
  });

  title.value = "";
  date.value = "";
  time.value = "";
  isEdit.value = false;
  editId.value = "";
};
</script>

<template>
  <div class="todos_wrapper">
    <div>
      <div class="title_btn_wrapper">
        <input
          type="text"
          id="name"
          placeholder=" task name can be bolo bala"
          @input="handleSetTitle"
          :value="title"
        />
        <button @click="handleAddTodo">
          {{ isEdit ? "save todo" : "Add todo" }}
        </button>
      </div>
    </div>
    <div class="todo_wrapper" v-for="(todo, index) in todos" :key="index">
      <label
        style="display: flex; gap: 4px; align-items: center"
        for="select_todo"
      >
        <input
          type="checkbox"
          id="select_todo"
          @change="() => toggleSelect(todo.id)"
        />
        <p>{{ todo.name }}</p>
      </label>
      <div>
        <button class="delete_btn" @click="() => handleEdit(todo.id)">
          <IconEditPen />
        </button>
        <button class="delete_btn" @click="() => handleDelete(todo.id)">
          <IconTrashBin />
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.todos_wrapper {
  border: 1px solid #a2a0a0;
  padding: 24px;
  margin-block: 30px;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  background-color: white;
  margin: 0 auto;
  max-width: 490px;
  width: 100%;
}

.time_date_wrapper {
  flex-direction: row-reverse;
  display: flex;
  gap: 16px;
}

input {
  flex: 1;
  padding: 16px 10px;
  background-color: transparent;
  outline: none;
  border: 1px solid #a2a0a0;
  border-radius: 8px;
  color: white;
}

button {
  background-color: red;
  color: white;
  font-size: 16px;
  font-weight: 500;
  padding: 11px 24px;
  outline: none;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.todo_wrapper {
  display: flex;
  gap: 12px;
  background-color: white;
  padding: 8px 12px;
  border-radius: 8px;
  justify-content: space-between;
  align-items: center;
  transition: all ease-in-out 300ms;
}
.todo_wrapper:hover {
  background-color: #c5c2c229;
  cursor: pointer;
}
.todo_wrapper div {
  color: #373434;
  display: flex;
  justify-content: space-between;
}

.error {
  color: #ff5a5a;
  font-size: 14px;
  margin-top: -4px;
  margin-bottom: 4px;
}
.title_btn_wrapper {
  position: relative;
  display: flex;
  margin-top: 14px;
}
.title_btn_label {
  font-size: 16px;
  font-weight: 500;
  text-transform: capitalize;
}

.title_btn_wrapper input {
  border-radius: 60px;
  padding: 20px 16px;
  flex: 1;
  color: #000000;
  font-weight: 300;
  font-size: 16px;
}
.title_btn_wrapper input::placeholder {
  text-transform: lowercase;
}
.title_btn_wrapper input:focus {
  border-color: rgb(62, 62, 233);
  box-shadow: 0px 4px 2px 0px #00000025;
}

.title_btn_wrapper button {
  position: absolute;
  right: 4px;
  top: 50%;
  transform: translate(0%, -50%);
  height: 90%;
  border-radius: 60px;
}
.delete_btn {
  padding: 8px 12px;
  background-color: transparent;
}
.delete_btn:hover {
  background-color: rgba(255, 0, 0, 0.092);
}
</style>
