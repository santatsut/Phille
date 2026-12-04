<script>
import emailjs from 'emailjs-com'
import { getFirestore, collection, addDoc, onSnapshot } from 'firebase/firestore'
import { nextTick } from 'vue'
import { app } from './firebase.js'

const db = getFirestore(app)

const formatDate = (date) => date.toLocaleDateString('en-CA')

export default {
  data() {
    return {
      name: '',
      comment: '',
      comments: [],
      email: '',
      message: '',
      status: '',
      commentStatus: '',
      isCommenting: false,
      unsubscribeComments: null,
    }
  },
  watch: {
    async isCommenting(newValue) {
      if (newValue) {
        await nextTick()
        document.getElementById('commentsList')?.scrollIntoView({
          behavior: 'smooth',
          block: 'start',
        })
      }
    },
  },
  mounted() {
    this.unsubscribeComments = onSnapshot(
      collection(db, 'comments'),
      (snapshot) => {
        this.comments = snapshot.docs.map((doc) => doc.data())
      },
      (error) => {
        console.error('Firestore error:', error)
        this.commentStatus = 'Comments are temporarily unavailable.'
      },
    )
  },
  beforeUnmount() {
    this.unsubscribeComments?.()
  },
  methods: {
    async addComment() {
      if (!this.name.trim() || !this.comment.trim()) return

      this.commentStatus = ''
      try {
        await addDoc(collection(db, 'comments'), {
          name: this.name.trim(),
          comment: this.comment.trim(),
          createdAt: formatDate(new Date()),
        })
        this.name = ''
        this.comment = ''
        this.commentStatus = 'Your comment has been added.'
      } catch (error) {
        console.error('Comment submission error:', error)
        this.commentStatus = 'Could not add your comment. Please try again.'
      }
    },

    async sendEmail() {
      this.status = 'Sending...'
      try {
        await emailjs.send(
          'service_t1ywmsn',
          'template_asi0i9v',
          {
            from_email: this.email,
            message: this.message,
          },
          'dkOakACNLQcKxYR1B',
        )
        this.status = 'Message sent successfully!'
        this.email = ''
        this.message = ''
      } catch (error) {
        console.error('EmailJS error:', error)
        this.status = 'Failed to send message. Please try again later.'
      }
    },
  },
}
</script>

<template>
  <section id="contact" class="contact-section">
    <div class="contact-heading">
      <p class="eyebrow">Have something in mind?</p>
      <h2>Let’s make<br /><span>something great.</span></h2>
      <p class="contact-intro">Send a message or leave a comment. I’d love to hear from you.</p>
    </div>

    <div class="contact-panel">
      <div class="contact-tabs" role="tablist" aria-label="Contact options">
        <button
          id="contact-tab"
          type="button"
          role="tab"
          :aria-selected="!isCommenting"
          aria-controls="contact-form-panel"
          :class="{ active: !isCommenting }"
          @click="isCommenting = false"
        >
          Contact me
        </button>
        <button
          id="comment-tab"
          type="button"
          role="tab"
          :aria-selected="isCommenting"
          aria-controls="comment-form-panel"
          :class="{ active: isCommenting }"
          @click="isCommenting = true"
        >
          Leave a comment
        </button>
      </div>

      <form
        v-if="!isCommenting"
        id="contact-form-panel"
        class="contact-form"
        role="tabpanel"
        aria-labelledby="contact-tab"
        @submit.prevent="sendEmail"
      >
        <label for="contact-email">Your email</label>
        <input
          id="contact-email"
          v-model="email"
          type="email"
          placeholder="you@example.com"
          autocomplete="email"
          required
        />
        <label for="contact-message">Your message</label>
        <textarea
          id="contact-message"
          v-model="message"
          placeholder="Tell me a little about it..."
          rows="5"
          required
        ></textarea>
        <button class="submit-button" type="submit">Send message <span aria-hidden="true">↗</span></button>
        <p v-if="status" class="form-status" role="status">{{ status }}</p>
      </form>

      <div v-else id="comment-form-panel" class="comment-panel" role="tabpanel" aria-labelledby="comment-tab">
        <form class="contact-form" @submit.prevent="addComment">
          <label for="comment-name">Your name</label>
          <input
            id="comment-name"
            v-model="name"
            type="text"
            placeholder="How should we call you?"
            autocomplete="name"
            required
          />
          <label for="comment-message">Your comment</label>
          <textarea
            id="comment-message"
            v-model="comment"
            placeholder="Write a comment..."
            rows="4"
            required
          ></textarea>
          <button class="submit-button" type="submit">Add comment <span aria-hidden="true">↗</span></button>
          <p v-if="commentStatus" class="form-status" role="status">{{ commentStatus }}</p>
        </form>

        <div id="commentsList" class="comments-list">
          <h3>Comments <span>{{ comments.length }}</span></h3>
          <p v-if="!comments.length && !commentStatus" class="empty-comments">Be the first to leave a comment.</p>
          <article v-for="(entry, index) in comments" :key="index" class="comment-item">
            <strong>{{ entry.name }}</strong>
            <p>{{ entry.comment }}</p>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact-section {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(380px, 1.1fr);
  gap: clamp(40px, 9vw, 125px);
  align-items: start;
  padding: clamp(74px, 10vw, 128px) 0;
  border-top: 1px solid var(--line);
  scroll-margin-top: 84px;
}

.eyebrow {
  margin: 0 0 13px;
  color: var(--accent-dark);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

h2 {
  margin: 0;
  font-family: var(--font-display);
  font-size: clamp(2.6rem, 5.5vw, 4.5rem);
  font-weight: 700;
  letter-spacing: -0.07em;
  line-height: 1.04;
}

h2 span {
  color: var(--accent);
}

.contact-intro {
  max-width: 325px;
  margin: 20px 0 0;
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.8;
}

.contact-panel {
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: var(--surface);
  box-shadow: 0 18px 50px rgba(39, 49, 42, 0.06);
}

.contact-tabs {
  display: grid;
  grid-template-columns: 1fr 1fr;
  padding: 8px;
  border-bottom: 1px solid var(--line);
  background: #f9faf8;
}

.contact-tabs button {
  min-height: 42px;
  border: 0;
  border-radius: 7px;
  color: var(--muted);
  background: transparent;
  cursor: pointer;
  font-size: 0.8rem;
  font-weight: 600;
  transition: color 180ms ease, background 180ms ease, box-shadow 180ms ease;
}

.contact-tabs button.active {
  color: var(--ink);
  background: white;
  box-shadow: 0 1px 5px rgba(32, 37, 34, 0.1);
}

.contact-form {
  display: flex;
  flex-direction: column;
  padding: 25px clamp(18px, 3vw, 30px) 28px;
}

.contact-form label {
  margin: 0 0 7px;
  color: #48524b;
  font-size: 0.75rem;
  font-weight: 700;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  margin-bottom: 18px;
  padding: 12px 13px;
  border: 1px solid var(--line);
  border-radius: 7px;
  color: var(--ink);
  background: #fcfdfb;
  font-size: 0.85rem;
}

.contact-form input::placeholder,
.contact-form textarea::placeholder {
  color: #9aa39b;
}

.contact-form textarea {
  min-height: 120px;
  resize: vertical;
}

.submit-button {
  min-height: 46px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  border: 0;
  border-radius: 7px;
  color: white;
  background: var(--ink);
  cursor: pointer;
  font-size: 0.83rem;
  font-weight: 700;
  transition: background 180ms ease, transform 180ms ease;
}

.submit-button:hover {
  transform: translateY(-1px);
  background: var(--accent-dark);
}

.form-status {
  margin: 12px 0 0;
  color: var(--muted);
  font-size: 0.8rem;
  text-align: center;
}

.comment-panel {
  max-height: 650px;
  overflow-y: auto;
}

.comments-list {
  padding: 0 clamp(18px, 3vw, 30px) 25px;
  scroll-margin-top: 100px;
}

.comments-list h3 {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 14px;
  font-family: var(--font-display);
  font-size: 0.98rem;
}

.comments-list h3 span {
  color: var(--muted);
  font-size: 0.72rem;
  font-weight: 500;
}

.empty-comments {
  color: var(--muted);
  font-size: 0.82rem;
}

.comment-item {
  padding: 13px 0;
  border-top: 1px solid var(--line);
}

.comment-item strong {
  font-size: 0.8rem;
}

.comment-item p {
  margin: 4px 0 0;
  color: var(--muted);
  font-size: 0.82rem;
  line-height: 1.6;
  overflow-wrap: anywhere;
}

@media (max-width: 780px) {
  .contact-section {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .contact-intro {
    max-width: 440px;
  }
}

@media (max-width: 480px) {
  .contact-section {
    gap: 25px;
  }

  .contact-tabs button {
    font-size: 0.72rem;
  }
}
</style>
