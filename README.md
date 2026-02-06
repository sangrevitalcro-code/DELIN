import React, { useState } from "react";

export default function MiniRedSocial() { const [user, setUser] = useState({ name: "Mi Perfil" }); const [postText, setPostText] = useState(""); const [posts, setPosts] = useState([ { id: 1, author: "Admin", text: "Bienvenido a tu red social 💙" }, ]);

const publishPost = () => { if (!postText.trim()) return; setPosts([ { id: Date.now(), author: user.name, text: postText }, ...posts, ]); setPostText(""); };

return ( <div className="min-h-screen bg-gray-100 flex justify-center"> <div className="w-full max-w-xl p-4"> <h1 className="text-2xl font-bold mb-4 text-blue-600">MiRedSocial</h1>

<div className="bg-white p-4 rounded-2xl shadow mb-4">
      <textarea
        className="w-full border rounded-xl p-2"
        placeholder="¿Qué estás pensando?"
        value={postText}
        onChange={(e) => setPostText(e.target.value)}
      />
      <button
        onClick={publishPost}
        className="mt-2 bg-blue-600 text-white px-4 py-2 rounded-xl"
      >
        Publicar
      </button>
    </div>

    {posts.map((post) => (
      <div
        key={post.id}
        className="bg-white p-4 rounded-2xl shadow mb-3"
      >
        <p className="font-semibold text-blue-700">{post.author}</p>
        <p className="text-gray-700">{post.text}</p>
      </div>
    ))}
  </div>
</div>

); }
