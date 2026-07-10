##### **src/views/DashboardView.vue**





const selectedCam = ref(null)

const liveUrl = ref("")

const apiBase = window.autoview?.apiUrl || ""

let timer = null



const apiUrl =

&#x20;window.autoview?.apiUrl ||

&#x20;""







async function show(cam){



&#x20; console.log("🎥 START LIVE:", cam.id)



&#x20; selectedCam.value = cam



&#x20; // stop old timer

&#x20; if(timer){

&#x20;   clearInterval(timer)

&#x20;   timer = null

&#x20; }



&#x20; // clear image (optional)

&#x20; liveUrl.value = ""



&#x20; // 👉 ONLY USE ELECTRON PIPELINE

&#x20; if(window.autoview){



&#x20;   await window.autoview.showCamera(cam.id)



&#x20; }else{



&#x20;   await fetch(apiUrl + `/api/camera/${cam.id}`)



&#x20;   // Start live video polling for browser

&#x20;   liveUrl.value = apiBase + `/api/live/jpeg?cam=${cam.id}\&t=` + Date.now()

&#x20;   timer = setInterval(()=>{

&#x20;     liveUrl.value = apiBase + `/api/live/jpeg?cam=${cam.id}\&t=` + Date.now()

&#x20;   }, 1000)



&#x20; }

}





<template>



<div class="right">



&#x20;   <EventPanel />



&#x20;   <img

&#x20;     v-if="selectedCam"

&#x20;     :src="liveUrl"

&#x20;     style="width:100%; margin-top:20px;"

&#x20;   />



</div>







##### **server/routes /main.js**



ipcMain.handle("show-camera", async (e, id) => {

&#x20; const cam = await dbGet(`SELECT \* FROM cameras WHERE id=?`, \[id])

&#x20; if(cam){

&#x20;   startPipeline(\[{

&#x20;     ...cam,           //change

&#x20;     enabled: 1

&#x20;   }], 1)

&#x20; }

&#x20; return { ok: true }

})







##### **server/routes/WebApiServer.js**



&#x20;if(req.url.startsWith("/api/camera/")){



&#x20;     const id = Number(req.url.split("/").pop())



&#x20;     const cam = await dbGet(`

&#x20;       SELECT \* FROM cameras WHERE id=?

&#x20;     `,\[id])



&#x20;     if(cam){



&#x20;       startPipeline(\[{

&#x20;         ...cam,

&#x20;         enabled: 1

&#x20;       }],1)



&#x20;     }



&#x20;     res.end("OK")

&#x20;     return

&#x20;   }

&#x20;   

&#x20;   // camera update



&#x20;   if(req.url.startsWith("/api/cameras/update") \&\& req.method === "POST"){



&#x20;     let body = ""



&#x20;     req.on("data", chunk => body += chunk)



&#x20;     req.on("end", async ()=>{



&#x20;       try{



&#x20;         const data = JSON.parse(body)



&#x20;         await dbRun(`

&#x20;           UPDATE cameras SET

&#x20;             name=?,

&#x20;             rtsp\_url=?,

&#x20;             address=?,

&#x20;             lat=?,

&#x20;             lng=?,

&#x20;             enabled=?,    

&#x20;             people\_count\_enabled=?,

&#x20;             people\_count\_type=?

&#x20;           WHERE id=?

&#x20;         `,\[

&#x20;           data.name,

&#x20;           data.rtsp\_url,

&#x20;           data.address,

&#x20;           data.lat,

&#x20;           data.lng,

&#x20;           data.enabled ? 1 : 0,

&#x20;           data.people\_count\_enabled ? 1 : 0,

&#x20;           data.people\_count\_type || "ai",

&#x20;           data.id

&#x20;         ])



&#x20;         res.writeHead(200, { "Content-Type":"application/json" })

&#x20;         res.end(JSON.stringify({ ok:true }))



&#x20;       }catch(e){

&#x20;         console.error(e)

&#x20;         res.writeHead(500)

&#x20;         res.end(JSON.stringify({ ok:false }))

&#x20;       }



&#x20;     })



&#x20;     return

&#x20;   }









