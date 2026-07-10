#### server/main.js



app.post("/api/start-live-test", async (req, res) => {



&#x20; const payload = req.body



&#x20; const url = payload.url

&#x20; const name = payload.name



&#x20; await startPipeline(\[{

&#x20;   id: payload.id || "test",

&#x20;   rtsp\_url: url,

&#x20;   name: name,

&#x20;   enabled: 1

&#x20; }], 1)



&#x20; res.json({ ok: true })



})

