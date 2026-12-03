export default {
  async fetch(request, env) {
    const corsHeaders = {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "GET, POST, PUT, DELETE, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type",
    };

    if (request.method === "OPTIONS") {
      return new Response(null, { status: 204, headers: corsHeaders });
    }

    if (!env.DB) {
      return jsonResponse(
        { error: "D1 binding 'DB' belum dikonfigurasi pada Worker." },
        500,
        corsHeaders
      );
    }

    const url = new URL(request.url);
    const path = url.pathname;

    try {
      // 1. LOG MASUK (LOGIN)
      if (path === "/api/login" && request.method === "POST") {
        const { id, password } = await request.json();
        if (!id || !password) {
          return jsonResponse({ error: "ID pengguna dan kata laluan wajib diisi." }, 400, corsHeaders);
        }

        const user = await env.DB.prepare(
          "SELECT id, name, role, branch FROM users WHERE id = ? AND password = ?"
        )
          .bind(String(id).trim(), String(password))
          .first();

        if (!user) {
          return jsonResponse({ error: "ID pengguna atau kata laluan tidak sah." }, 401, corsHeaders);
        }

        return jsonResponse({ user }, 200, corsHeaders);
      }

      // 2. PENYEGERAKAN DATA AWAL (SYNC)
      if (path === "/api/sync" && request.method === "GET") {
        const [branches, assets, tickets, parts, users] = await Promise.all([
          env.DB.prepare("SELECT id, code, name, location FROM branches ORDER BY name ASC").all(),
          env.DB.prepare(
            "SELECT id, name, serial, brand, branch, status, last_ppm, next_ppm FROM assets ORDER BY id DESC"
          ).all(),
          env.DB.prepare(
            "SELECT id, asset_id, asset_name, branch, priority, issue, reported_by, reported_date, status, tech_notes FROM tickets ORDER BY reported_date DESC"
          ).all(),
          env.DB.prepare(
            "SELECT id, name, sku, category, stock, min_stock, unit FROM parts ORDER BY name ASC"
          ).all(),
          env.DB.prepare("SELECT id, name, role, branch FROM users ORDER BY name ASC").all(),
        ]);

        return jsonResponse(
          {
            branches: branches.results || [],
            assets: assets.results || [],
            tickets: tickets.results || [],
            parts: parts.results || [],
            users: users.results || [],
          },
          200,
          corsHeaders
        );
      }

      // 3. PENGURUSAN CAWANGAN (BRANCHES)
      if (path === "/api/branches" && request.method === "POST") {
        const { id, code, name, location } = await request.json();
        if (!id || !code || !name) {
          return jsonResponse({ error: "ID, kod, dan nama cawangan wajib diisi." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          "INSERT INTO branches (id, code, name, location) VALUES (?, ?, ?, ?)"
        )
          .bind(String(id).trim(), String(code).trim().toUpperCase(), String(name).trim(), String(location || "").trim())
          .run();

        return jsonResponse({ success: true }, 201, corsHeaders);
      }

      if (path === "/api/branches" && request.method === "DELETE") {
        const { id } = await request.json();
        if (!id) {
          return jsonResponse({ error: "ID cawangan diperlukan." }, 400, corsHeaders);
        }

        await env.DB.prepare("DELETE FROM branches WHERE id = ?").bind(String(id)).run();
        return jsonResponse({ success: true }, 200, corsHeaders);
      }

      // 4. ADUAN KEROSAKAN (TICKETS)
      if (path === "/api/tickets" && request.method === "POST") {
        const t = await request.json();
        if (!t.id || !t.branch || !t.priority || !t.issue) {
          return jsonResponse({ error: "Maklumat aduan tidak lengkap." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          `INSERT INTO tickets (
            id, asset_id, asset_name, branch, priority, issue, reported_by, reported_date, status, tech_notes
          ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`
        )
          .bind(
            String(t.id),
            String(t.asset_id || ""),
            String(t.asset_name || ""),
            String(t.branch),
            String(t.priority),
            String(t.issue),
            String(t.reported_by || ""),
            String(t.reported_date || new Date().toISOString().slice(0, 10)),
            String(t.status || "Baru"),
            String(t.tech_notes || "")
          )
          .run();

        return jsonResponse({ success: true }, 201, corsHeaders);
      }

      if (path === "/api/tickets" && request.method === "PUT") {
        const { id, status, tech_notes } = await request.json();
        if (!id || !status) {
          return jsonResponse({ error: "ID aduan dan status wajib diisi." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          "UPDATE tickets SET status = ?, tech_notes = ? WHERE id = ?"
        )
          .bind(String(status), String(tech_notes || ""), String(id))
          .run();

        return jsonResponse({ success: true }, 200, corsHeaders);
      }

      // 5. ASET & JADUAL SERVIS PPM (ASSETS)
      if (path === "/api/assets" && request.method === "POST") {
        const a = await request.json();
        if (!a.id || !a.name || !a.serial || !a.branch) {
          return jsonResponse({ error: "Maklumat aset tidak lengkap." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          `INSERT INTO assets (
            id, name, serial, brand, branch, status, last_ppm, next_ppm
          ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)`
        )
          .bind(
            String(a.id),
            String(a.name),
            String(a.serial),
            String(a.brand || ""),
            String(a.branch),
            String(a.status || "Beroperasi"),
            String(a.last_ppm || ""),
            String(a.next_ppm || "")
          )
          .run();

        return jsonResponse({ success: true }, 201, corsHeaders);
      }

      if (path === "/api/assets/ppm" && request.method === "PUT") {
        const { id, last_ppm, next_ppm } = await request.json();
        if (!id || !last_ppm || !next_ppm) {
          return jsonResponse({ error: "ID aset dan tarikh PPM wajib diisi." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          "UPDATE assets SET last_ppm = ?, next_ppm = ? WHERE id = ?"
        )
          .bind(String(last_ppm), String(next_ppm), String(id))
          .run();

        return jsonResponse({ success: true }, 200, corsHeaders);
      }

      // 6. INVENTORI ALAT GANTI (PARTS)
      if (path === "/api/parts" && request.method === "POST") {
        const p = await request.json();
        if (!p.id || !p.name) {
          return jsonResponse({ error: "ID dan nama alat ganti wajib diisi." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          "INSERT INTO parts (id, name, sku, category, stock, min_stock, unit) VALUES (?, ?, ?, ?, ?, ?, ?)"
        )
          .bind(
            String(p.id),
            String(p.name),
            String(p.sku || ""),
            String(p.category || "Am"),
            Number(p.stock ?? 0),
            Number(p.min_stock ?? 5),
            String(p.unit || "Unit")
          )
          .run();

        return jsonResponse({ success: true }, 201, corsHeaders);
      }

      if (path === "/api/parts/stock" && request.method === "PUT") {
        const { id, stock } = await request.json();
        if (!id || stock === undefined || stock === null || Number(stock) < 0) {
          return jsonResponse({ error: "ID alat ganti dan jumlah stok sah diperlukan." }, 400, corsHeaders);
        }

        await env.DB.prepare("UPDATE parts SET stock = ? WHERE id = ?")
          .bind(Number(stock), String(id))
          .run();

        return jsonResponse({ success: true }, 200, corsHeaders);
      }

      // 7. PENGURUSAN PENGGUNA (USERS)
      if (path === "/api/users" && request.method === "POST") {
        const u = await request.json();
        if (!u.id || !u.name || !u.password || !u.role || !u.branch) {
          return jsonResponse({ error: "Semua maklumat pengguna wajib diisi." }, 400, corsHeaders);
        }

        await env.DB.prepare(
          "INSERT INTO users (id, name, password, role, branch) VALUES (?, ?, ?, ?, ?)"
        )
          .bind(
            String(u.id).trim(),
            String(u.name).trim(),
            String(u.password),
            String(u.role),
            String(u.branch)
          )
          .run();

        return jsonResponse({ success: true }, 201, corsHeaders);
      }

      if (path === "/api/users" && request.method === "DELETE") {
        const { id } = await request.json();
        if (!id) {
          return jsonResponse({ error: "ID pengguna diperlukan." }, 400, corsHeaders);
        }

        if (String(id) === "admin") {
          return jsonResponse({ error: "Akaun utama admin tidak boleh dipadam." }, 400, corsHeaders);
        }

        await env.DB.prepare("DELETE FROM users WHERE id = ?").bind(String(id)).run();
        return jsonResponse({ success: true }, 200, corsHeaders);
      }

      return jsonResponse({ error: "Endpoint tidak dijumpai." }, 404, corsHeaders);
    } catch (err) {
      return jsonResponse(
        { error: err?.message || "Ralat pelayan dalaman." },
        500,
        corsHeaders
      );
    }
  },
};

function jsonResponse(data, status = 200, extraHeaders = {}) {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      ...extraHeaders,
      "Content-Type": "application/json; charset=utf-8",
    },
  });
}
