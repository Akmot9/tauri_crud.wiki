in the in src/App.vue
```vue
<template>
  <div class="container">
    <header>
      <h1>Tauri CRUD Example</h1>
      <p>A simple CRUD application using Tauri and Rust's Rusqlite</p>
    </header>
    <main>
      <section>
        <h2>Create Table Component</h2>
        <GetTable />
      </section>
    </main>
  </div>
</template>

<script setup>
// This starter template is using Vue 3 <script setup> SFCs
// Check out https://vuejs.org/api/sfc-script-setup.html#script-setup
import CreatTable from "./components/CreatTable.vue";
</script>
<style scoped>
</style>
```
in src/components/CreatTable.vue
```vue
<template>
    <div>
      <h1>Create Table</h1>
      <button @click="createTable">Create Table</button>
    </div>
</template>

<script>

import { invoke } from '@tauri-apps/api/tauri';

export default {
methods: {
    async createTable() {
    try {
        const response = await invoke('create_table');
        console.log('Table created:', response);
    } catch (error) {
        console.error('Error creating table:', error);
    }
    },
},
};
</script>
```
in src-tauri/src/main.rs 
```rust
// Prevents additional console window on Windows in release, DO NOT REMOVE!!
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]
use rusqlite::{Connection, params};
use serde::{Deserialize, Serialize};
use tauri::Result;
#[derive(Debug, Serialize, Deserialize, PartialEq, Clone)]
struct PacketInfo {
    mac_source: String,
    mac_destination: String,
    ethertype: String,
    ip_source: String,
    ip_destination: String,
    protocol: String,
    port_source: String,
    port_destination: String,
    count: u32,
}


#[tauri::command]
fn create_table() -> Result<()> {
    
    // Ouvrez une connexion à la base de données SQLite
    let conn = Connection::open("my_database.db").unwrap();

    // Créez une table pour stocker les données
    conn.execute(
        "CREATE TABLE IF NOT EXISTS packet_info (
            id INTEGER PRIMARY KEY,
            mac_source TEXT,
            mac_destination TEXT,
            ethertype TEXT,
            ip_source TEXT,
            ip_destination TEXT,
            protocol TEXT,
            port_source TEXT,
            port_destination TEXT,
            count INTEGER
        )",
        [],
    ).unwrap();
    println!("table created.");
    Ok(())

}
fn main() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![create_table])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```