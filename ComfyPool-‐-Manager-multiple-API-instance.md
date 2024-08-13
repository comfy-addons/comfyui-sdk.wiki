# ComfyPool

`ComfyPool` is a powerful class for managing multiple `ComfyApi` clients, designed to streamline the process of running AI image generation tasks across multiple ComfyUI instances. It provides efficient job scheduling, client management, and event handling capabilities.

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Key Components](#key-components)
4. [Usage](#usage)
5. [API Reference](#api-reference)
6. [Events](#events)
7. [Best Practices](#best-practices)

## Overview

ComfyPool allows you to:
- Manage multiple ComfyUI instances as a single resource pool
- Schedule and distribute jobs across available clients
- Handle authentication and system monitoring
- Provide a unified interface for running image generation tasks

## Installation

```bash
npm install @saintno/comfyui-sdk
```

## Key Components

### ComfyPool

The main class for managing a pool of ComfyApi clients.

### ComfyApi

Represents a single ComfyUI instance.

### PromptBuilder

Helps construct workflows for image generation tasks.

### CallWrapper

Wraps API calls with event handling for better control and monitoring.

## Usage

Here's a basic example of how to use ComfyPool:

```typescript
import { ComfyApi, ComfyPool, EQueueMode, PromptBuilder, CallWrapper } from '@saintno/comfyui-sdk';

// Define credentials for authentication
const credentials = {
  type: "basic",
  username: "username",
  password: "password",
};

// Create a pool of ComfyApi instances
const ApiPool = new ComfyPool(
  [
    new ComfyApi("http://localhost:8188", "node-1", { credentials }),
    new ComfyApi("http://localhost:8189", "node-2", { credentials }),
  ],
  EQueueMode.PICK_ZERO
);

// Set up event listeners
ApiPool.on("init", () => console.log("Pool is initializing"))
       .on("loading_client", (ev) => console.log("Loading client", ev.detail.clientIdx))
       .on("add_job", (ev) => console.log("Job added", ev.detail.jobIdx));

// Define a workflow using PromptBuilder
const Txt2ImgPrompt = new PromptBuilder(ExampleTxt2ImgWorkflow, [...]);

// Define a generation function
const generateFn = async (api: ComfyApi, clientIdx?: number) => {
  // Set up workflow inputs
  const workflow = Txt2ImgPrompt.input("checkpoint", "SDXL/realvisxlV40_v40LightningBakedvae.safetensors")
                                .input("seed", seed())
                                .input("step", 6)
                                // ... other inputs ...

  // Use CallWrapper to handle the API call
  return new Promise<string[]>((resolve) => {
    new CallWrapper(api, workflow)
      .onPending((promptId) => console.log(`[${clientIdx}]`, `#${promptId}`, "Task is pending"))
      .onStart((promptId) => console.log(`[${clientIdx}]`, `#${promptId}`, "Task is started"))
      // ... other event handlers ...
      .run();
  });
};

// Run multiple jobs using batch
const output = await ApiPool.batch(Array(10).fill("").map(() => generateFn));

console.log(output.flat());
```

## API Reference

### ComfyPool

- `constructor(clients: ComfyApi[], mode: EQueueMode = EQueueMode.PICK_ZERO)`
- `on<K extends keyof TComfyPoolEventMap>(type: K, callback: (event: TComfyPoolEventMap[K]) => void): this`
- `off<K extends keyof TComfyPoolEventMap>(type: K, callback: (event: TComfyPoolEventMap[K]) => void): this`
- `addClient(client: ComfyApi): void`
- `removeClient(client: ComfyApi): void`
- `changeMode(mode: EQueueMode): void`
- `run<T>(job: (client: ComfyApi, clientIdx?: number) => Promise<T>, weight?: number): Promise<T>`
- `batch<T>(jobs: Array<(client: ComfyApi, clientIdx?: number) => Promise<T>>, weight?: number): Promise<T[]>`

### EQueueMode

- `PICK_ZERO`: Picks the client with zero queue remaining (default)
- `PICK_LOWEST`: Picks the client with the lowest queue remaining
- `PICK_ROUTINE`: Picks clients in a round-robin manner

## Events

ComfyPool emits various events that you can listen to:

- `init`: Pool initialization
- `loading_client`: Client loading
- `add_job`: Job added to the queue
- `added`: Client added to the pool
- `auth_success`: Client authentication successful
- `auth_error`: Client authentication failed
- `executing`: Job execution started
- `executed`: Job execution completed
- `execution_error`: Job execution failed
- `system_monitor`: System monitoring update

## Best Practices

1. Use `PromptBuilder` to create reusable workflow templates.
2. Implement proper error handling in your generation functions.
3. Utilize the event system for logging and monitoring.
4. Consider using different `EQueueMode` settings based on your use case.
5. When using authentication, always use `getImage` instead of `getURL` to retrieve generated images.

By following this structure and utilizing the ComfyPool system, you can efficiently manage multiple ComfyUI instances and streamline your AI image generation tasks.