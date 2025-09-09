<script>
  let name = '';
  let email = '';
  let experience = '';
  let cvUrl = '';

  async function createCV() {
    const res = await fetch('http://localhost:4000/create-cv', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name, email, experience }),
    });

    const data = await res.json();
    if (data.pdfPath) {
      cvUrl = `http://localhost:4000${data.pdfPath}`;
    }
  }
</script>

<main>
  <h1>Resumate – Prototyyppi</h1>

  <form on:submit|preventDefault={createCV}>
    <input bind:value={name} placeholder="Nimi" />
    <input bind:value={email} placeholder="Sähköposti" />
    <textarea bind:value={experience} placeholder="Työkokemus"></textarea>
    <button type="submit">Luo CV</button>
  </form>

  {#if cvUrl}
    <a href={cvUrl} target="_blank">📄 Lataa CV</a>
  {/if}
</main>
