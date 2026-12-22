---
title: Transformer
slug:  
date: '2026-12-22'
tags:
  - 学习笔记
  - Transformer
status: published
---

# Attention解决了什么问题？
原基于RNN的seq2seq模型编码器所有信息都编码到了一个context向量中,这种方法的瓶颈在于：
1. 单个向量很难包含所有文本序列的信息
2. RNN递归地编码文本序列使得模型在处理长文本时面临非常大的挑战（比如RNN处理到第500个单词的时候，很难再包含1-499个单词中的所有信息了）

面对以上问题，Bahdanau等2014发布的[Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473) 和 Luong等2015年发布的[Effective Approaches to Attention-based Neural Machine Translation
](https://arxiv.org/abs/1508.04025)两篇论文中，提出了一种叫做注意力**attetion**的技术。通过attention技术，seq2seq模型极大地提高了机器翻译的质量。
归其原因是：attention注意力机制，使得seq2seq模型可以有区分度、有重点地关注输入序列。

一个注意力模型与经典的seq2seq模型主要有2点不同：
1. 编码器会把更多的数据传递给解码器。编码器把所有时间步的 hidden state（隐藏层状态）传递给解码器，而不是只传递最后一个 hidden state（隐藏层状态）
2. 注意力模型的解码器在产生输出之前，做了一个额外的attention处理。具体为：
  -  由于编码器中每个 hidden state（隐藏层状态）都对应到输入句子中一个单词，那么解码器要查看所有接收到的编码器的 hidden state（隐藏层状态）。
  -  给每个 hidden state（隐藏层状态）计算出一个分数（先忽略这个分数的计算过程）。
  -  所有hidden state（隐藏层状态）的分数经过softmax进行归一化。
  -  将每个 hidden state（隐藏层状态）乘以所对应的分数，从而能够让高分对应的  hidden state（隐藏层状态）会被放大，而低分对应的  hidden state（隐藏层状态）会被缩小。
  -  将所有hidden state根据对应分数进行加权求和，得到对应时间步的context向量。
所以，attention可以简单理解为：一种有效的加权求和技术，其艺术在于如何获得权重。
# Transformer
