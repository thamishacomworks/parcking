#### layout.vue



async function testLayout() {

&#x20; try {

/\*

&#x20;   const payload = {

&#x20;     count: selectedLayout.value,

&#x20;     slots: slots.value.map(s => ({

&#x20;       index: s.index,

&#x20;       cameraId: s.cameraId

&#x20;     }))

&#x20;   }

\*/

&#x20;   await window.autoview.startLayout({

&#x20;     count: selectedLayout.value

&#x20;   })



&#x20;   // await window.autoview.startLayout(payload)



&#x20; } catch (e) {

&#x20;   console.log("testLayout error:", e)

&#x20; }

}



async function stopAll() {

&#x20; try {

&#x20;   window.autoview.stopStream()

&#x20; } catch {}

}





#### main.js







ipcMain.handle("start-layout", async (e, payload) => {



&#x20; try {



&#x20;   const count = Number(payload.count || 1)

&#x20;   const seconds = Number(payload.seconds || 10)



&#x20;   await runLayout(count, seconds)



&#x20;   return { ok: true }



&#x20; } catch (err) {

&#x20;   console.error(err)

&#x20;   return { ok: false }

&#x20; }

})

